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