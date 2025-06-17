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
    MODERATOR ||--o{ EVENT : creates
    EVENT ||--o{ SHARELINK : has

    MODERATOR {
        int id PK
        string name
        string email
    }

    EVENT {
        int id PK
        string name
        date open_date
        date close_date
        int moderator_id FK
    }

    SHARELINK {
        int id PK
        int event_id FK
        string url
    } 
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