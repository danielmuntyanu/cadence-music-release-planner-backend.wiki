# File Storage

Covers, avatars, banners and song audio live in **one private S3-compatible bucket**. MinIO runs locally; Cloudflare R2 in production. Switching is configuration only.

## Two upload paths

| | Images | Audio |
|---|---|---|
| Typical size | up to 30 MB | 50–500 MB (WAV masters) |
| Route | browser → API → storage | browser → **storage directly** |
| Processing | validated, resized, re-encoded | none: kept bit-exact |
| Why | small, and must be made safe and lightweight | too large to pass through the server twice |

## Images

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
flowchart LR
    U[Multipart upload] --> I{Real JPEG, PNG<br/>or WebP?}
    I -- no --> E1[400]
    I -- yes --> D{Header: ≤ 8000 px<br/>per side?}
    D -- no --> E2[400]
    D -- yes --> P[Auto-rotate · resize ·<br/>flatten · JPEG 85%<br/>no metadata]
    P --> S[(Private bucket)]
    D -- yes, covers --> O[Original, byte for byte] --> S
```

| Kind | Result |
|---|---|
| `AVATAR` | 512 × 512, centre crop |
| `BANNER` | up to 1600 px wide |
| `ARTWORK` | 1400 × 1400 for the app **+ the untouched original** for distributors (usually 3000 × 3000) |

- **Format by content.** A `.png` that is really a JPEG is detected as JPEG; a renamed HTML file is rejected.
- **Decompression bombs.** Width and height are read from the header without decoding pixels: a 2 MB file claiming 50 000 × 50 000 px is rejected before it can exhaust memory.
- **Privacy.** Re-encoding drops EXIF, including GPS coordinates from phone photos.
- **Never upscaled.** Small images keep their size instead of turning blurry.

### Storage that follows the transaction

A file upload and a database update are two systems. `ImageUploadService` keeps them consistent:

| Event | Effect on storage |
|---|---|
| Transaction **rolls back** after an upload | the new file is deleted |
| Transaction **commits** after a replacement | the old file is deleted |
| Deleting fails | logged, never fails the request: a leftover file is harmless, a lost record is not |

Every upload gets a new UUID key, so a replaced image has a new URL and no browser shows a stale copy.

## Audio: direct uploads in three steps

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as API
    participant S as Storage (MinIO / R2)

    B->>A: POST /files/uploads {fileName, sizeBytes}
    A->>A: owner? audio extension? size ≤ 500 MB?
    A-->>B: {key, uploadUrl, headers} — signed PUT, 15 min,<br/>exact Content-Type and Content-Length
    B->>S: PUT uploadUrl (file, progress bar)
    S-->>B: 200
    B->>A: POST /files {key, fileName, displayName}
    A->>S: HEAD key (exists? real size?)
    A->>A: key starts with users/{me}/? not used yet?
    A-->>B: 201 SongFile (with signed playback URL)
```

What makes it safe:

| Check | Stops |
|---|---|
| `Content-Type` and `Content-Length` are part of the signature | uploading a bigger or different file with a valid link |
| Type decided by extension, stored as a canonical MIME type | browsers reporting `audio/x-wav`, `audio/wave` or nothing |
| Key must start with `users/{currentUser}/song-files/` | claiming another user's upload to get a link to their audio |
| `storage_key` is unique | confirming one upload twice, which would let one delete break the other |
| Size taken from `HEAD`, never from the request | lying about the size |

The browser's request to storage goes through a bare HTTP client: no API base URL, no cookies, no XSRF header, no token refresh — none of them belong in a request to storage.

## Signed URLs

| Link | Lifetime | Cached | Used for |
|---|---|---|---|
| Read | 1 hour | yes, re-signed at 75 % of its life | showing images, playing audio |
| Download | 5 minutes | no | saving a file under a readable name |
| Upload | 15 minutes | no | direct audio uploads |

- **Caching read links** gives the browser the same URL for the same image, so it is served from the browser cache instead of downloaded again.
- **Download links** carry `Content-Disposition: attachment` with two names: an ASCII fallback and an RFC 5987 UTF-8 name, so *“Lía Montes - cover.png”* keeps its accents. Characters file systems reject (`/ \ : * ? " < > |`) are replaced.
- **Expired links during playback** are renewed once by the player and playback resumes where it stopped.

## Cleanup

| When | What is removed from storage |
|---|---|
| A file is deleted | its audio |
| A song is deleted | all its audio files |
| A release is deleted | both cover copies and the audio of every song |
| An artist or user image is replaced or removed | the previous file |

Rows are removed by cascade; storage objects are removed explicitly, after commit — the database knows nothing about the bucket.
