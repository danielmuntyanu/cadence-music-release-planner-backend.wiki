# Architecture

A layered Spring Boot application, organised **by feature**: each domain owns its entity, repository, service, controller, DTOs and exceptions.

## Request lifecycle

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
flowchart LR
    C([Client]) -->|HTTPS + cookies| F[JWT cookie filter]
    F --> CT[Controller<br/><i>validates DTO</i>]
    CT --> S["Service<br/><i>@Transactional</i>"]
    S --> FI[Finder<br/><i>ownership check</i>]
    S --> M[Mapper]
    S --> R[(Repository<br/>PostgreSQL)]
    S --> ST[(Storage<br/>MinIO / R2)]
    CT -.->|exception| H[GlobalExceptionHandler]
    H -.->|JSON error| C
```

## Package layout

| Package | Responsibility |
|---|---|
| `auth` · `security` | Login, refresh, logout, JWT filter, `CustomUserDetails` |
| `users` | Accounts and profiles |
| `artists` | Artist roster, socials, images |
| `releases` | Releases, filtering specifications, artwork |
| `release_artists` | The ordered link between releases and artists |
| `songs` | Tracklist, song files, direct uploads |
| `media` | Image validation and processing, upload lifecycle |
| `storage` | S3 client, signed URLs, download names |
| `mappers` | Entity ↔ DTO conversion |
| `contracts` | Service interfaces |
| `enums` | `Genre`, `ReleasePhase`, `ReleaseType`, `SongStatus`, `SocialPlatform` |
| `global` | `GlobalExceptionHandler` |

Every feature keeps its exceptions in its own `exceptions` subpackage (`songs/exceptions/SongNotFoundException`).

## Patterns

| Pattern | Where | Why |
|---|---|---|
| **Layered architecture** | Controller → Service → Repository | Each layer has one job: HTTP, rules, persistence |
| **Programming to interfaces** | `contracts.*Service`, `StorageService`, `MediaUrlResolver` | Services are mocked in tests; MinIO and R2 share one implementation |
| **DTO + Mapper** | `*RequestDTO` / `*ResponseDTO`, `*Mapper` | Entities never leave the service layer; the API shape is explicit |
| **Rich domain model** | `ReleaseEntity.addSong / reorderSongs`, `SongEntity.addFile / setPrimaryFile` | Invariants (gapless track numbers, one main file) live next to the data and cannot be bypassed |
| **Finder components** | `ReleaseFinder`, `SongFinder` | One place decides ownership, shared by every service |
| **Specification** | `ReleaseSpecifications` | Filters compose (`ownedBy`, `inPhases`, `hasArtist`…) into one query; ownership is always applied first |
| **Centralised error handling** | `GlobalExceptionHandler` | Domain exceptions map to one JSON error shape and the right status code |
| **Transaction synchronisation** | `ImageUploadService` | Storage follows the database: rollback deletes new files, commit deletes old ones |
| **Configuration properties** | `StorageProperties`, `AudioUploadProperties` | Typed, validated settings; profiles swap MinIO for R2 |
| **Injectable clock** | `S3StorageService` | Signed-URL caching is tested by moving time, not by waiting |

## Design decisions

| Decision | Reasoning |
|---|---|
| **Ordered many-to-many through `ReleaseArtistEntity`** | A release has several artists in a chosen order, the first being the primary one. An explicit join entity carries the `position`. |
| **No unique constraint on `(release_id, position)`** | PostgreSQL checks uniqueness after every statement, so swapping two tracks would fail mid-update. The domain method guarantees the order instead, and an integration test guards it. |
| **Derived values computed on read** | Progress, song count and the explicit mark come from the songs in the mapper. Nothing to keep in sync, and the order of statuses is defined once, in the enum. |
| **`ON DELETE SET NULL` on the primary file** | Hibernate deletes orphans before it runs updates, so removing the main file would otherwise violate the foreign key. |
| **Storage keys independent of releases** | `users/{id}/song-files/{uuid}.wav` never has to move if a song moves. |
| **`LocalDate` for release dates** | A release date is a calendar day, not a moment; no time-zone shifts. |
| **Enum sorting is not offered** | Enums are stored as strings, so sorting by phase would be alphabetical, not the lifecycle order. Sort fields are whitelisted. |
| **Batch fetching** | `default_batch_fetch_size=50` turns N+1 lazy loads (artists, songs, files) into one `IN (…)` query per page. |
