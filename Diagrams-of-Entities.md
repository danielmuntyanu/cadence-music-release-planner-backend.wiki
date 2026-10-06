# Chen Annotation
```mermaid
---
title: Chen Annotation Diagram
config:
  theme: neo-dark
---
flowchart LR

    %% ==================== ENTITIES ====================
    users["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>users</div>"]
    tickets["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>tickets</div>"]
    artists["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>artists</div>"]
    socials["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>socials</div>"]
    releases["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>releases</div>"]
    songs["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>songs</div>"]
    pitchings["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>pitchings</div>"]
    tasks["<div style='padding:14px 28px; min-width:120px; font-size:24px;'>tasks</div>"]

    %% ==================== RELATIONSHIPS (Chen diamonds) ====================
    rel1{Submits}
    rel2{ConcernsArtist}
    rel3{ConcernsRelease}
    rel4{Owns}
    rel5{Creates}
    rel6{Has}
    rel7{Contains}
    rel8{PitchesFor}
    rel9{Assigns}
    rel10{RelatesToArtist}
    rel11{RelatesToSong}
    rel12{RelatesToRelease}

    %% ==================== EDGES WITH CARDINALITY ====================
    users -- "1" --- rel1
    rel1 -- "N" --- tickets

    tickets -- "1" --- rel2
    rel2 -- "1" --- artists

    tickets -- "1" --- rel3
    rel3 -- "1" --- releases

    users -- "1" --- rel4
    rel4 -- "N" --- artists

    artists -- "1" --- rel5
    rel5 -- "N" --- releases

    artists -- "1" --- rel6
    rel6 -- "1" --- socials

    releases -- "1" --- rel7
    rel7 -- "N" --- songs

    pitchings -- "1" --- rel8
    rel8 -- "1" --- releases

    users -- "1" --- rel9
    rel9 -- "N" --- tasks

    tasks -- "N" --- rel10
    rel10 -- "1" --- artists

    tasks -- "N" --- rel11
    rel11 -- "1" --- songs

    tasks -- "1" --- rel12
    rel12 -- "1" --- releases

    %% ==================== STYLING ====================
    classDef entity fill:#2b6cb0,stroke:#1a365d,color:#fff,stroke-width:1px
    classDef relationship fill:#c53030,stroke:#742a2a,color:#fff,stroke-width:1px

    class users,tickets,artists,socials,releases,songs,pitchings,tasks entity
    class rel1,rel2,rel3,rel4,rel5,rel6,rel7,rel8,rel9,rel10,rel11,rel12 relationship
```

# Crow's Foot
```mermaid
--- 
title: Crow's Foot diagram
config:
  theme: neo-dark
---
erDiagram
    direction LR
    
    users {
        Long id PK
        String email
        String first_name
        String last_name
        String avatar_url
        String password
        SubscriptionPlan plan
        UserRole role
        Instant createdAt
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

    pitchings {
        Long id PK
        Long release_id FK
        Long song_id FK
        String title
        String text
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
        TaskStatus status
    }
    
    users||--|{tickets:"  "
    tickets||--o|artists:"  "
    tickets||--o|releases:"  "
    
    users||--|{artists:"  "
    artists||--|{releases:"  "
    artists||--||socials:"  "
    releases||--|{songs:"  "
    pitchings||--||releases:"  "

    users||--|{tasks:"  "
    tasks}|--o|artists:"  "
    tasks}|--o|songs:"  "
    tasks||--o|releases:"  "
    

```
