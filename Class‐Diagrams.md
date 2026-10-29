# Class Diagrams

The main classes only: enough to show the style every other feature follows. Getters, setters and Lombok-generated members are omitted.

## 1. Domain model

Every record belongs to a user. A release links to artists through an ordered join entity; songs and their files are owned by their parent and removed with it.

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
classDiagram
    direction LR

    class UserEntity {
        Long id
        String username
        String email
        String password
        Set~Role~ roles
    }
    class UserProfileEntity {
        String displayName
        String bio
        String avatarKey
        String avatarUrl
    }
    class ArtistEntity {
        Long id
        String name
        String description
        Genre genre
        String avatarKey
        String bannerKey
        List~Social~ socials
        long releaseCount
    }
    class ReleaseEntity {
        Long id
        String name
        ReleaseType type
        ReleasePhase phase
        Genre primaryGenre
        Genre secondaryGenre
        LocalDate releaseDate
        LocalDate originalReleaseDate
        String notes
        String artworkKey
        String artworkOriginalKey
        Instant createdAt
        +replaceArtists(List~ArtistEntity~)
        +addSong(SongEntity) SongEntity
        +removeSong(SongEntity)
        +reorderSongs(List~Long~)
    }
    class ReleaseArtistEntity {
        int position
    }
    class SongEntity {
        Long id
        String title
        int position
        Integer durationSeconds
        String isrc
        SongStatus status
        boolean explicit
        String lyrics
        +addFile(SongFileEntity) SongFileEntity
        +removeFile(SongFileEntity)
        +setPrimaryFile(SongFileEntity)
    }
    class SongFileEntity {
        Long id
        String storageKey
        String displayName
        String originalFilename
        String contentType
        long sizeBytes
        Instant uploadedAt
    }

    UserEntity "1" -- "1" UserProfileEntity : profile
    UserEntity "1" --> "*" ArtistEntity : owns
    UserEntity "1" --> "*" ReleaseEntity : owns
    ReleaseEntity "1" *-- "*" ReleaseArtistEntity : artists (ordered)
    ReleaseArtistEntity "*" --> "1" ArtistEntity
    ReleaseEntity "1" *-- "*" SongEntity : songs (ordered)
    SongEntity "1" *-- "*" SongFileEntity : files
    SongEntity "0..1" --> "0..1" SongFileEntity : primaryFile
```

| Relation | Rule |
|---|---|
| Release → artists | Ordered; the first is the primary artist. Deleting an artist removes only the link (`ON DELETE CASCADE` on the join row), never the release. |
| Release → songs | `cascade = ALL`, `orphanRemoval`; positions always run 0, 1, 2… |
| Song → files | Newest first; the first uploaded file becomes the primary one |
| Song → primary file | A reference, not a flag per file: the database guarantees at most one. `ON DELETE SET NULL`. |

## 2. Enums

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
classDiagram
    direction LR
    class ReleasePhase {
        <<enumeration>>
        PLANNING
        PRODUCTION
        PRE_RELEASE
        PROMO
        CATALOG
    }
    class ReleaseType {
        <<enumeration>>
        SINGLE
        EP
        ALBUM
        ...
    }
    class SongStatus {
        <<enumeration>>
        WRITING
        ARRANGEMENT
        RECORDING
        MIXING_MASTERING
        DONE
        +progress() double
    }
    class ImageKind {
        <<enumeration>>
        AVATAR
        BANNER
        ARTWORK
    }
```

`SongStatus.progress()` turns the position in the workflow into a fraction (WRITING = 0, DONE = 1). Release progress is the average over its songs, so adding a status never needs a second table of weights.

## 3. A feature, end to end: songs

Every feature has the same shape. Controllers depend on interfaces from `contracts`; services do the work inside a transaction; finders own the access rules; mappers own the API shape.

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
classDiagram
    direction TB

    class SongController {
        <<RestController>>
        +getAll(user, releaseId)
        +create(user, releaseId, SongRequestDTO)
        +replace(user, releaseId, songId, SongRequestDTO)
        +updateStatus(user, releaseId, songId, dto)
        +reorder(user, releaseId, SongOrderRequestDTO)
        +delete(user, releaseId, songId)
    }
    class SongService {
        <<interface>>
    }
    class SongServiceImpl {
        <<Service, Transactional>>
    }
    class ReleaseFinder {
        <<Component>>
        +findOwned(userId, releaseId) ReleaseEntity
    }
    class SongFinder {
        <<Component>>
        +findOwned(userId, releaseId, songId) SongEntity
    }
    class SongRepository {
        <<JpaRepository>>
        +findByIdAndReleaseId(id, releaseId)
    }
    class SongMapper {
        <<Component>>
        +toResponse(SongEntity) SongResponseDTO
        +toEntity(SongRequestDTO) SongEntity
        +replace(SongEntity, SongRequestDTO)
    }
    class ImageUploadService {
        <<Service>>
        +deleteAfterCommit(key)
    }
    class GlobalExceptionHandler {
        <<RestControllerAdvice>>
    }

    SongController --> SongService
    SongService <|.. SongServiceImpl
    SongServiceImpl --> ReleaseFinder
    SongServiceImpl --> SongFinder
    SongServiceImpl --> SongRepository
    SongServiceImpl --> SongMapper
    SongServiceImpl --> ImageUploadService : remove audio after commit
    SongFinder --> ReleaseFinder
    SongFinder --> SongRepository
    SongController ..> GlobalExceptionHandler : exceptions
```

`SongFinder` first checks that the release belongs to the user, then looks for the song **inside that release**. `/releases/1/songs/99` can never reach a song of release 2, even one the same user owns.

## 4. Storage and media

```mermaid
---
config:
  theme: neo-dark
  look: neo
---
classDiagram
    direction TB

    class StorageService {
        <<interface>>
        +upload(key, bytes, contentType)
        +delete(key)
        +describe(key) Optional~StoredObjectInfo~
        +signedReadUrl(key) String
        +presignPut(key, contentType, length, ttl) PresignedUpload
        +presignDownload(key, filename, ttl) String
    }
    class S3StorageService {
        -S3Client s3
        -S3Presigner presigner
        -Clock clock
        -Map signedUrlCache
    }
    class ImageProcessor {
        +process(bytes, ImageKind) ProcessedImage
        +inspect(bytes) ImageFormat
    }
    class ImageUploadService {
        +store(prefix, ImageKind, file) String
        +storeOriginal(prefix, file) String
        +deleteAfterCommit(key)
    }
    class MediaUrlResolver {
        <<interface>>
        +resolve(key) String
    }
    class StorageMediaUrlResolver
    class SongFileServiceImpl {
        +startUpload(...) SongFileUploadResponseDTO
        +confirmUpload(...) SongFileResponseDTO
        +downloadLink(...) DownloadLinkDTO
    }
    class ReleaseMapper
    class ArtistMapper

    StorageService <|.. S3StorageService
    MediaUrlResolver <|.. StorageMediaUrlResolver
    StorageMediaUrlResolver --> StorageService
    ImageUploadService --> ImageProcessor
    ImageUploadService --> StorageService
    SongFileServiceImpl --> StorageService
    SongFileServiceImpl --> ImageUploadService
    ReleaseMapper --> MediaUrlResolver
    ArtistMapper --> MediaUrlResolver
```

| Class | Role |
|---|---|
| `S3StorageService` | One private bucket. Caches signed read URLs and re-signs them when a quarter of their lifetime is left, so the browser can cache images. |
| `ImageProcessor` | Validates by content, reads dimensions from the header only, resizes and re-encodes as JPEG without metadata |
| `ImageUploadService` | Ties storage to the transaction: deletes new files on rollback, old ones after commit |
| `MediaUrlResolver` | Turns a stored key into a signed URL inside mappers, so entities never know about storage |
