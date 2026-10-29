# Security

Cadence stores unreleased music and artwork, so privacy is a core requirement, not an add-on. The design rests on four ideas:

| Principle | How |
|---|---|
| **Tokens never touch JavaScript** | JWTs live in `HttpOnly` cookies; the frontend cannot read or leak them |
| **Every request proves who sent it** | Short-lived access token, refresh token rotation through a dedicated endpoint, CSRF token on writes |
| **Every query proves ownership** | Data is scoped to the signed-in user in the service layer, not just hidden in the UI |
| **No file is ever public** | Private bucket; images and audio reach the browser only through short-lived signed URLs |

---

## Cookie-based JWT authentication

Stateless authentication with two tokens, both delivered as cookies.

| | Access token | Refresh token |
|---|---|---|
| Purpose | Authenticates every API request | Obtains a new access token |
| Lifetime | `<ACCESS_TOKEN_TTL>` (short) | `<REFRESH_TOKEN_TTL>` (long) |
| Sent to | every `/api/v1/**` request | only `POST /auth/refresh` (cookie `Path` restricted) |
| Cookie flags | `HttpOnly` · `Secure` · `SameSite=<VALUE>` | `HttpOnly` · `Secure` · `SameSite=<VALUE>` |
| Library | jjwt, HMAC-SHA signature | jjwt, HMAC-SHA signature |

### Why cookies and not `localStorage`

| Threat | `localStorage` token | `HttpOnly` cookie |
|---|---|---|
| XSS reads the token | ✗ any injected script can steal it | ✓ invisible to JavaScript |
| Token sent automatically | — | needs CSRF protection → handled below |
| Survives a page reload | ✓ | ✓ |

### Login and refresh

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
sequenceDiagram
    autonumber
    participant B as Browser (Vue)
    participant A as API
    participant DB as PostgreSQL

    B->>A: POST /auth/login {username, password}
    A->>DB: load user
    A->>A: BCrypt.matches(password, hash)
    A-->>B: 200 + Set-Cookie: access, refresh (HttpOnly, Secure)

    B->>A: GET /releases (access cookie)
    A->>A: JWT filter: verify signature and expiry
    A-->>B: 200

    Note over B,A: later — the access token has expired
    B->>A: GET /releases
    A-->>B: 401
    B->>A: POST /auth/refresh (refresh cookie)
    A-->>B: 200 + new access cookie
    B->>A: GET /releases (retried once)
    A-->>B: 200
```

The frontend's axios interceptor handles steps 7–11 transparently:

- **Only `401` triggers a refresh.** `403` means "authenticated but not allowed": refreshing would not help.
- **Parallel `401`s share one refresh request**, so ten failing calls do not cause ten refreshes.
- **Each request is retried at most once**, and login, refresh and logout are never retried, so there are no loops.
- **If refresh fails**, the session is ended in the UI and the user is sent to log in.

### Logout

`POST /auth/logout` overwrites both cookies with `Max-Age=0` and the same `Path`, so the browser deletes them. On the client, cached artists and releases are cleared and the audio player stops, so private audio never keeps playing for the next person at the computer.

### Status codes

| Code | Meaning |
|---|---|
| `401` | **Any** token problem: missing, malformed, bad signature, expired |
| `403` | Valid user, but not the owner of the resource |

Keeping these apart lets the client react correctly: refresh on `401`, show an error on `403`.

---

## CSRF protection

Cookies are sent automatically, so a malicious page could try to make the browser send a request on the user's behalf. Spring Security's **double-submit cookie** pattern prevents it:

| Step | |
|---|---|
| 1 | The API sets a readable `XSRF-TOKEN` cookie |
| 2 | axios copies it into the `X-XSRF-TOKEN` header on every state-changing request (`withXSRFToken`) |
| 3 | Spring compares header and cookie. A foreign site cannot read the cookie, so it cannot forge the header |

## CORS

Only the frontend origin is allowed, with credentials:

| Setting | Value |
|---|---|
| Allowed origins | the frontend URL (`https://localhost:5173` locally), never `*` |
| Allow credentials | `true` — required for cookies |
| Allowed methods | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS` |

Storage has its own CORS rule for direct uploads, allowing `PUT` from the same origin only.

## HTTPS everywhere

API, frontend and MinIO run on HTTPS **locally too**, with mkcert certificates. `Secure` cookies behave exactly as in production, and the browser never sees mixed content.

---

## Authorization: ownership on every query

Hiding other users' data in the UI is not security. Every service method resolves the resource **through its owner**:

| Mechanism | Guarantees |
|---|---|
| `@AuthenticationPrincipal CustomUserDetails` | The user id comes from the verified token, never from the request body or URL |
| `ReleaseFinder.findOwned(userId, releaseId)` | `404` if missing, `403` if it belongs to someone else |
| `SongFinder` | The song is looked up **inside** the release from the URL: `/releases/1/songs/99` cannot reach a song of release 2 |
| `ReleaseSpecifications.ownedBy` | Applied first to every list query, never optional |
| Artist ids in a release | Loaded with `findAllByIdInAndUserId`: another user's artist id is simply "not found" |

## Private file storage

| Rule | Detail |
|---|---|
| Private bucket | No anonymous read: a direct URL without a signature returns `403` (covered by a test) |
| Signed read URLs | 1 hour, generated per response |
| Signed download URLs | 5 minutes, created only when the user clicks *Download* |
| Unguessable keys | `users/{id}/song-files/{uuid}.wav` — though privacy never depends on it |
| Uploads verified, never trusted | The confirmed key must start with the user's prefix, exist in storage, and not be used yet; the size comes from storage, not from the client |
| Size and type in the signature | A signed `PUT` for 2 MB of `audio/wav` rejects 3 MB or `text/html` |

Details: [File Storage](File-Storage).

## Input handling

| Risk | Defence |
|---|---|
| SQL injection | Spring Data JPA and Criteria specifications — always parameterised, no string-built SQL |
| Invalid input | Bean Validation on every request DTO (`@NotBlank`, `@Size`, `@Pattern`, cross-field `@AssertTrue`) |
| Mass assignment | Separate request DTOs: server-owned fields (`artworkUrl`, ids, owner) cannot be sent |
| Malicious images | Format detected from the content, not the name; dimensions read from the header before decoding (decompression bombs); re-encoded without EXIF (no GPS data) |
| Sorting by internal fields | Sort keys whitelisted: `name`, `releaseDate`, `createdAt` |
| Passwords | Stored as BCrypt hashes |
| Error leaks | Storage errors return a neutral message; details go to the logs |

## Known limitations

Honest list of what an MVP does not do yet:

| Not yet | Plan |
|---|---|
| Rate limiting on login | At the reverse proxy (NGINX) in production |
| Account lockout after failed logins | Together with rate limiting |
| Generic `500` messages | Replace exception messages with a neutral text before public deployment |
| Cleanup of abandoned uploads | Bucket lifecycle rule for `song-files/` objects without a database record |
