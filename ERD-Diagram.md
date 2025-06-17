### User ERD diagram
```mermaid
erDiagram
    USER {
        int id PK
        string name
        string email
    }
    EVENT {
        int id PK
        string name
        datetime start_time
        datetime end_time
    }
    QUESTION {
        int id PK
        int event_id FK
        int user_id FK
        text text
        datetime created_at
        boolean is_anonymous "Hide author info when true"
    }
    VOTE {
        int id PK
        int question_id FK
        int user_id FK
        datetime created_at
    }

    USER ||--o{ QUESTION : "submits"
    EVENT ||--o{ QUESTION : "contains"
    QUESTION ||--o{ VOTE : "receives"
    USER ||--o{ VOTE : "casts"
```
### Moderator ERD Diagram
```mermaid
erDiagram
    USER {
        int id PK
        string name
        string role
    }
    EVENT {
        int id PK
        string name
        datetime start_time
        datetime end_time
    }
    QUESTION {
        int id PK
        int event_id FK
        int user_id FK
        boolean answered
        boolean hidden
        text moderator_note
    }
    TAG {
        int id PK
        string name
    }
    QUESTION_TAG {
        int question_id FK
        int tag_id FK
    }

    EVENT       ||--o{ QUESTION       : "contains"
    USER        ||--o{ QUESTION       : "asks"
    QUESTION    ||--o{ QUESTION_TAG   : "tagged via"
    TAG         ||--o{ QUESTION_TAG   : "used in"
```
---
title: Event creationg
---
```mermaid
erDiagram
    USER {
        int id PK           "User ID"
        string name         "Moderator’s name"
        string email        "Moderator’s email"
        string role         "e.g. 'moderator'"
    }
    EVENT {
        int id PK           "Event ID"
        string name         "Event name (required, ≤100 chars)"
        date open_date      "Optional"
        date close_date     "Must be after open_date"
        string share_link   "Auto-generated access URL"
    }
    EVENT_USER {
        int event_id FK     "Which event"
        int user_id FK      "Which user"
        datetime added_at   "When they were added"
    }

    USER       ||--o{ EVENT_USER : "added to"
    EVENT      ||--o{ EVENT_USER : "has participants"
```
 ---
 title: Questions and filtering
 ---
```mermaid

erDiagram
    USER {
        int id PK           "User ID"
        string name         "Author name"
        string email        "Author email"
    }
    QUESTION {
        int id PK           "Question ID"
        int event_id FK     "Event reference"
        int user_id FK      "Who asked"
        text text           "Question text"
        datetime created_at "When asked"
        boolean answered    "Marked answered"
    }
    VOTE {
        int id PK           "Vote ID"
        int question_id FK  "Which question"
        int user_id FK      "Who voted"
        datetime created_at "When voted"
    }

    USER     ||--o{ QUESTION : "submits"
    QUESTION ||--o{ VOTE     : "receives"
    USER     ||--o{ VOTE     : "casts"
```

### Presenter ERD Diagram
```mermaid
erDiagram
    EVENT {
        int id PK
        string name
        datetime start_time
        datetime end_time
        string presenter_link
    }
    QUESTION {
        int id PK
        int event_id FK
        text text
        datetime created_at
        boolean answered
    }
    VOTE {
        int id PK
        int question_id FK
        datetime created_at
    }

    EVENT    ||--o{ QUESTION : "contains"
    QUESTION ||--o{ VOTE     : "receives"
```