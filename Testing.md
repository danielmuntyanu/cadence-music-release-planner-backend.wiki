# Testing

## Results

| Metric | Value |
|---|---|
| Tests | **`510`** |
| Line coverage | **`95.64%`** |

<img width="320" height="628" alt="testing-backend" src="https://github.com/user-attachments/assets/157d3100-6fd6-43cf-9332-52fafaa136bd" />

## Stack

| Tool | Role |
|---|---|
| JUnit 5 | Test runner, `@Nested` groups, `@ParameterizedTest` |
| Mockito | Mocks and spies for unit tests |
| Hamcrest | Readable assertions: `assertThat(titles(), contains("Intro", "Outro"))` |
| Spring MockMvc (standalone) | Controller tests without a Spring context |
| Spring Boot Test | Full application context for integration tests |
| Testcontainers | Real PostgreSQL 17 and MinIO in Docker |
| JaCoCo | Coverage report |

## Test pyramid

| Level | What it proves | Examples |
|---|---|---|
| **Domain** | Invariants inside entities | `SongEntityTest` — gapless positions, safe reorder; `SongEntityFilesTest` — one primary file |
| **Unit** | Services, mappers, utilities with mocked dependencies | `ReleaseServiceImplTest`, `SongFileServiceImplTest`, `SongMapperTest`, `DownloadNamesTest` |
| **Web** | Routes, validation, status codes, JSON shape | `ReleaseControllerTest`, `SongControllerTest`, `SongFileControllerTest` |
| **Integration** | The whole stack on real infrastructure | `ReleaseIntegrationTest`, `SongIntegrationTest`, `SongFileIntegrationTest`, `S3StorageServiceIntegrationTest` |

## Conventions

| Convention | Why |
|---|---|
| Names read as behaviour: `delete_songOfAnotherRelease_throwsAndKeepsTheTracklist` | A failing test explains itself |
| Ids outside the `Long` cache range (`1000L`, `5100L`) | An accidental `==` between `Long` ids fails the test instead of passing by luck |
| Real collaborators where they matter (`ReleaseFinder`, mappers) | Ownership and mapping are tested for real, not mocked away |
| Integration tests log in with real cookies | Security is part of what is tested |
| `spring.sql.init.mode=never` in integration tests | Seed data never leaks into assertions |
| Pinned container images in `TestImages` | Reproducible runs |

## What integration tests catch that unit tests cannot

| Test | Catches |
|---|---|
| Swapping two tracks on PostgreSQL | someone adding a unique constraint on `(release_id, position)` |
| Deleting the primary audio file | a missing `ON DELETE SET NULL` (Hibernate deletes orphans before updates) |
| A signed `PUT` straight to MinIO | signature or checksum mismatches between SDK and storage |
| An unsigned `GET` to the bucket | a bucket accidentally made public |
| Bob confirming Alice's upload key | a broken ownership check on uploads |
| Deleting a release | audio left behind in storage |

## Running

```bash
# All tests (Docker must be running for Testcontainers)
./mvnw test

# One class
./mvnw test -Dtest=SongFileServiceImplTest

# Coverage report → target/site/jacoco/index.html
./mvnw verify
```
