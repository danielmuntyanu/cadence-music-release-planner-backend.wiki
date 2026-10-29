# API Reference

Base URL: `https://localhost:8443/api/v1` (local).
Every endpoint except registration and login requires an authenticated session (see [Security](Security)).

## Conventions

| Rule | Example |
|---|---|
| JSON fields are **camelCase** | `displayName`, `primaryGenre`, `releaseDate` |
| `PATCH` changes only the fields that are sent; **`null` means "keep"** | `{ "name": "Night Drive" }` leaves everything else untouched |
| In `PATCH`, an **empty string clears** a text field | `{ "notes": "" }` |
| `PUT` replaces the whole resource or pair; **`null` clears** | `PUT /dates` with `releaseDate: null` removes the date |
| Dates are ISO calendar days; timestamps are ISO-8601 instants | `"2026-12-04"`, `"2026-10-28T10:00:00Z"` |
| Lists are paginated Spring pages | `?page=0&size=24&sort=createdAt,desc` |
| Media URLs in responses are **signed and short-lived** | refetch the resource for a fresh link |
| Errors share one shape | `{ "message": "Release 42 not found" }` |

## Authentication

| Method | Path | Description |
|---|---|---|
| `POST` | `/users` | Register. Body: `username`, `email`, `password`, `displayName` |
| `POST` | `/auth/login` | Log in; sets the access and refresh cookies |
| `POST` | `/auth/refresh` | Issue a new access token from the refresh cookie |
| `POST` | `/auth/logout` | Clear both cookies |
| `GET` | `/auth/me` | The current user |

## Current user

| Method | Path | Description |
|---|---|---|
| `GET` | `/users/me` | Profile of the signed-in user |
| `PATCH` | `/users/me` | Update username, email, display name, bio or avatar link |
| `PUT` | `/users/me/avatar` | Upload an avatar (multipart `file`) |
| `DELETE` | `/users/me/avatar` | Remove the avatar |
| `DELETE` | `/users/me` | Delete the account and its files |

## Artists

| Method | Path | Description |
|---|---|---|
| `GET` | `/artists` | All artists of the user, with `releaseCount` |
| `POST` | `/artists` | Create. `name` is unique per user |
| `GET` | `/artists/{id}` | One artist |
| `PATCH` | `/artists/{id}` | Update name, bio, genre, socials |
| `DELETE` | `/artists/{id}` | Delete; releases stay, only the link is removed |
| `PUT` · `DELETE` | `/artists/{id}/avatar` | Upload (multipart) or remove the avatar |
| `PUT` · `DELETE` | `/artists/{id}/banner` | Upload (multipart) or remove the banner |

## Releases

| Method | Path | Description |
|---|---|---|
| `GET` | `/releases` | Paginated, filtered list (see below) |
| `POST` | `/releases` | Create. `name` and `primaryGenre` required; `type` defaults to `SINGLE`, `phase` to `PLANNING` |
| `GET` | `/releases/{id}` | One release, with derived `songCount`, `doneSongCount`, `progressPercent`, `explicit` |
| `PATCH` | `/releases/{id}` | `name`, `type`, `notes`, `artistIds` (order matters) |
| `PATCH` | `/releases/{id}/phase` | `{ "phase": "PROMO" }` |
| `PUT` | `/releases/{id}/genres` | `{ "primaryGenre", "secondaryGenre" }`; they must differ |
| `PUT` | `/releases/{id}/dates` | `{ "releaseDate", "originalReleaseDate" }`; the original must be earlier |
| `PUT` | `/releases/{id}/artwork` | Upload a cover (multipart, up to 30 MB). Keeps a resized copy and the original |
| `DELETE` | `/releases/{id}/artwork` | Remove both copies of the cover |
| `GET` | `/releases/{id}/artwork/download` | `{ url, expiresAt }`: a 5-minute link to the original, saved as `"<Release> - cover.png"` |
| `DELETE` | `/releases/{id}` | Delete the release, its songs and every stored file |

### Filtering and sorting `GET /releases`

| Parameter | Type | Example |
|---|---|---|
| `phase` | repeatable enum | `?phase=PRODUCTION&phase=PROMO` |
| `type` | repeatable enum | `?type=EP` |
| `genre` | repeatable enum | `?genre=POP&genre=ROCK` |
| `artistId` | number | `?artistId=7` |
| `q` | text, case-insensitive | `?q=night` |
| `sort` | `name` · `releaseDate` · `createdAt`, with `asc` / `desc` | `?sort=releaseDate,asc` |
| `page` · `size` | numbers, `size` ≤ 100 | `?page=1&size=24` |

Any other sort field is rejected with `400`: enums are stored as text, so sorting by them would follow the alphabet, not the release lifecycle.

## Songs

All under `/releases/{releaseId}/songs`.

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | The tracklist in order, with `trackNumber`, `primaryFileId`, `fileCount` |
| `POST` | `/` | Add a song at the end |
| `GET` | `/{songId}` | One song |
| `PUT` | `/{songId}` | Replace every field; `null` clears optional ones |
| `PATCH` | `/{songId}/status` | `{ "status": "MIXING_MASTERING" }` |
| `PUT` | `/order` | `{ "songIds": [12, 9, 15] }`: the **complete** new order |
| `DELETE` | `/{songId}` | Delete; later tracks move up, audio is removed from storage |

**Song body**

| Field | Rule |
|---|---|
| `title` | required, ≤ 150 |
| `durationSeconds` | 1 … 10 800, optional |
| `isrc` | `CC-XXX-YY-NNNNN`, hyphens optional, any case; stored as 12 upper-case characters |
| `status` | `WRITING` · `ARRANGEMENT` · `RECORDING` · `MIXING_MASTERING` · `DONE` |
| `lyrics` | ≤ 20 000, optional |
| `explicit` | boolean, optional (missing = `false`) |

A stale order (a song added or removed in another tab) is rejected with `400`, so no track is ever lost or duplicated.

## Song audio files

All under `/releases/{releaseId}/songs/{songId}`. See [File Storage](File-Storage) for the upload flow.

| Method | Path | Description |
|---|---|---|
| `GET` | `/files` | The song's files, newest first, each with a signed playback `url` |
| `POST` | `/files/uploads` | **Step 1.** `{ fileName, sizeBytes }` → `{ key, uploadUrl, headers, expiresAt }` |
| `POST` | `/files` | **Step 3.** `{ key, fileName, displayName? }` → the created file (`201`) |
| `PATCH` | `/files/{fileId}` | Rename: `{ "displayName": "Master v5" }` |
| `PUT` | `/primary-file` | `{ "fileId": 81 }` marks the main file; `null` clears it |
| `GET` | `/files/{fileId}/download` | A 5-minute link that saves the file under its display name |
| `DELETE` | `/files/{fileId}` | Delete the record and the audio |

Accepted audio: WAV, AIFF, FLAC, MP3, M4A, AAC, OGG — up to 500 MB.

## Status codes

| Code | When |
|---|---|
| `200` · `201` · `204` | Success; `201` with a `Location` header on create |
| `400` | Validation failed, invalid image or audio, stale track order, unknown sort field, unconfirmed upload |
| `401` | Missing, invalid or expired token — the client refreshes and retries once |
| `403` | Authenticated, but the resource belongs to another user |
| `404` | Not found |
| `409` | Duplicate: a username, email, artist name or release name already in use |
| `413` | Upload larger than the limit |
| `503` | Storage temporarily unavailable |
