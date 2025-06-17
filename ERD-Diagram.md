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