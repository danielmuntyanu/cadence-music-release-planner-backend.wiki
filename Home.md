# Cadence — Backend

> **The release workspace for independent musicians.**
> Artists, releases, tracklists, audio versions and artwork — kept together, private to their owner.

This is the REST API behind Cadence: a Spring Boot service that stores the catalog in PostgreSQL and the media files in private S3-compatible storage (MinIO locally, Cloudflare R2 in production).

The frontend lives in its own repository: **[cadence-frontend](https://github.com/danielmuntyanu/cadence-music-release-planner-frontend/wiki)**.

---

## What the API does

| Area | What it covers |
|---|---|
| 🔐 **Accounts** | Registration, cookie-based JWT sessions, profile and avatar |
| 🎤 **Artists** | A roster of artist profiles with avatar, banner, bio and social links |
| 💿 **Releases** | Singles, EPs and albums with phases, genres, dates, notes and several artists in order |
| 🎵 **Songs** | An ordered tracklist with production statuses, ISRC, lyrics and an explicit flag |
| 🎧 **Audio files** | Several versions per song (demo, mix, master), one marked as the main file |
| 🖼 **Artwork** | A resized cover for the app plus the untouched original for distributors |
| 📈 **Progress** | Release progress, song count and explicit mark derived from the songs on every read |

## Highlights

| | |
|---|---|
| **Private by design** | No file is ever public. Every image and audio file is served through a short-lived signed URL, and every query is scoped to its owner. |
| **Direct-to-storage uploads** | Masters up to 500 MB go from the browser straight to storage through a signed `PUT`; the API only signs and verifies. |
| **Safe image pipeline** | Uploads are checked by content, size-limited before decoding, auto-rotated, resized and re-encoded without metadata. |
| **Nothing trusted from the client** | Upload confirmations are verified against storage: the key must belong to the user, exist, and be used once. |
| **Storage that follows the database** | New files are removed if a transaction rolls back; old files are removed only after it commits. |
| **Endpoints shaped by intent** | `PATCH` for partial edits, `PUT` for pairs that change together, small endpoints for one-click actions. |
| **Tested on real infrastructure** | Integration tests run against PostgreSQL and MinIO in Testcontainers, with real login cookies. |

## Wiki pages

| Page | Contents |
|---|---|
| [Get Started](Get-Started) | Prerequisites, local HTTPS, Docker services, running the API |
| [Architecture](Architecture) | Layers, package layout and the patterns used throughout |
| [Class Diagrams](Class-Diagrams) | Domain model, service layer and storage, in Mermaid |
| [API Reference](API-Reference) | Every endpoint, request conventions and error codes |
| [Security](Security) | Cookie-based JWT authentication, CSRF, CORS, ownership checks |
| [File Storage](File-Storage) | Signed URLs, the image pipeline and direct audio uploads |
| [Testing](Testing) | Test strategy, tools and coverage |

## Stack at a glance

| Layer | Technology |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot · Spring Web · Spring Data JPA · Spring Security · Bean Validation |
| Database | PostgreSQL 17 |
| Auth | JWT (jjwt) in HttpOnly cookies |
| Storage | AWS SDK v2 for S3 · MinIO (local) · Cloudflare R2 (production) |
| Images | Java ImageIO · Thumbnailator |
| Tests | JUnit 5 · Mockito · Hamcrest · MockMvc · Testcontainers |
