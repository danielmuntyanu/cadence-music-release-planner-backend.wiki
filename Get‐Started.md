# Get Started

Run the API locally over HTTPS, with PostgreSQL and MinIO in Docker.

## Prerequisites

| Tool | Version | Why |
|---|---|---|
| JDK | 25 | Runs the API |
| Maven | 3.9+ (or the bundled `./mvnw`) | Builds and runs it |
| Docker + Docker Compose | recent | PostgreSQL, MinIO and Testcontainers |
| [mkcert](https://github.com/FiloSottile/mkcert) | 1.4+ | Trusted local certificates, so everything runs on HTTPS |

## 1. Clone

```bash
git clone https://github.com/danielmuntyanu/cadence-music-release-planner-backend.git
cd cadence-music-release-planner-backend
```

## 2. Local certificates

The API, the frontend and MinIO all run on HTTPS locally, exactly like in production. Browsers block mixed content, so a page served over HTTPS cannot load images or audio from plain HTTP storage.

```bash
# Trust the mkcert root in the system store AND in the JDK that runs the API
JAVA_HOME="$(/usr/libexec/java_home -v 25)" mkcert -install   # macOS
# JAVA_HOME=/path/to/jdk-25 mkcert -install                    # Linux / Windows

# Certificate for MinIO: it expects exactly these two file names
mkdir -p .certs/minio
mkcert -cert-file .certs/minio/public.crt -key-file .certs/minio/private.key localhost 127.0.0.1 ::1
chmod 644 .certs/minio/private.key   # readable by the MinIO process in the container
```

> [!IMPORTANT]
> The JVM keeps its own trust store (`cacerts`). If `mkcert -install` ran without `JAVA_HOME`, the API fails to reach MinIO with `PKIX path building failed`. Run it again for the JDK that Maven or your IDE uses (`mvn -v` shows it), and again after every JDK update.

`.certs/` is in `.gitignore`: private keys never reach the repository.

<!-- TODO: add the steps for the API's own HTTPS keystore (server.ssl.*) as configured in the project -->

## 3. Start PostgreSQL and MinIO

```bash
docker compose up -d
```

| Service | Address | Notes |
|---|---|---|
| PostgreSQL 17 | `localhost:5432` | database `cadence` |
| MinIO S3 API | `https://localhost:9000` | private bucket, created on startup |
| MinIO console | `https://localhost:9001` | browse stored files |

## 4. Run the API

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=postgres,minio
```

The API listens on `https://localhost:8443`, with every endpoint under `/api/v1`.

## Configuration

### Spring profiles

| Profile | Use | Storage |
|---|---|---|
| `postgres` + `minio` | local development | MinIO in Docker, bucket created automatically |
| `postgres` + `r2` | production | Cloudflare R2, credentials from the environment |

Switching from MinIO to R2 is configuration only: endpoint, `region=auto` and keys. No code changes.

### Environment variables

| Variable | Default (local) | Used for |
|---|---|---|
| `POSTGRES_DB` · `POSTGRES_USER` · `POSTGRES_PASSWORD` | `cadence` · `cadence` · `secret` | Database |
| `MINIO_ROOT_USER` · `MINIO_ROOT_PASSWORD` | `cadence` · `cadence-secret` | MinIO container |
| `STORAGE_ACCESS_KEY` · `STORAGE_SECRET_KEY` | same as MinIO | The API's storage client |
| `JWT_SECRET` | — | Token signing key <!-- TODO: confirm the property name --> |

### Useful properties

| Property | Value | Meaning |
|---|---|---|
| `storage.signed-url-ttl` | `1h` | Links for showing and playing files |
| `storage.download-url-ttl` | `5m` | One-off links for saving a file |
| `storage.audio.max-bytes` | `524288000` (500 MB) | Largest audio upload |
| `storage.audio.upload-url-ttl` | `15m` | Time to finish a direct upload |
| `spring.servlet.multipart.max-file-size` | `30MB` | Largest image upload |
| `spring.data.web.pageable.max-page-size` | `100` | Upper bound for `size` |

## Demo data

`data.sql` seeds a demo account with two artists and the EP **Neon Siesta** by Lía Montes: five songs, one in every production status.

| Username | Password |
|---|---|
| `user1` | `<PASSWORD>` |

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `SSLException: Unsupported or unrecognized SSL message` | MinIO runs on plain HTTP | Check `--certs-dir` and the mounted path in `compose.yml` match, then `docker compose up -d --force-recreate minio` |
| `PKIX path building failed` | The JDK does not trust mkcert | `JAVA_HOME=<jdk> mkcert -install` |
| Upload from the browser `blocked by CORS policy` | MinIO does not allow the frontend origin | Set `MINIO_API_CORS_ALLOW_ORIGIN=https://localhost:5173` and recreate the container |
| Images still on `http://` after a change | Signed URLs are cached | Restart the API |
