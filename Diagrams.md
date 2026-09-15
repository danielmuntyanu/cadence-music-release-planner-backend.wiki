# Chen Annotation


# Crow's Foot
```mermaid
--- 
title: Crow's Foot diagram
config:
  theme: neo-dark
---
erDiagram
    direction TB
    
    users {
        Long id PK
        String username
        String first_name
        String last_name
        String email
        String avatar_url
        String password
        SubscriptionPlan plan
        boolean blacklisted
    }

    tickets {
        Long id PK
        LocalDate date
        TicketReason reason
        String subject
        String message
        String attachment_url "nullable"
        Long release_id FK "nullable"
        Long artist_id FK "nullable"
    }

    artists {
        Long id PK
        Long user_id FK
        String name
        String avatar_url
        String banner_url
    }

    socials {
        Long id PK
        Long artist_id FK
        String youtube
        String instagram
        String xcom
        String facebook
        String soundcloud
    }

    releases {
        Long id PK
        Long artist_id FK
        String title
        Genre primary_genre
        Genre secondary_genre
        LocalDate release_date
        LocalDate original_release_date
        String artwork_url
    }

    songs {
        Long id PK
        Long release_id FK
        String title
        String featuring
        String text
        String file_url
        String irpc_code
        String upc_code
    }

    tasks {
        Long id PK
        Long artist_id FK
        TaskType type
        String title
        String text
        LocalDateTime datetime
        Long release_id FK "nullable"
        Long song_id FK "nullable"
    }
    
    users ||--|{ tickets
    tickets ||--|o artists
    tickets ||--|o releases
    
    users ||--|{ artists
    artists ||--|{ releases
    artists ||--|| socials
    releases ||--|{ songs
    
    users ||--|{ tasks
    tasks 
    tasks }|--|o songs
    tasks ||--|o releases
    

```
