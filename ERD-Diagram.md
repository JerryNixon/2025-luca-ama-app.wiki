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
---
title: Event management
---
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


```mermaid
---
title: Question management
---
 erDiagram
    EVENT ||--o{ QUESTION : includes
    QUESTION ||--o{ STAR : has
    QUESTION ||--o{ ANSWER : has
    QUESTION ||--o{ QUESTION : groups

    EVENT {
        int id PK
        string name
    }

    QUESTION {
        int id PK
        int event_id FK
        string author
        string content
        int votes
        boolean is_answered
        boolean is_starred
        boolean is_grouped
        int parent_question_id FK
    }

    STAR {
        int id PK
        int question_id FK
        datetime starred_at
    }

    ANSWER {
        int id PK
        int question_id FK
        string answer_text
        datetime answered_at
    } 
```


```mermaid
---
title: Event management
---
 erDiagram
    QUESTION ||--o{ PRESENTERNOTE : has
    EVENT ||--|| STAGEDQUESTION : has
    STAGEDQUESTION ||--|| QUESTION : stages

    QUESTION {
        int id PK
        int event_id FK
        string content
    }

    PRESENTERNOTE {
        int id PK
        int question_id FK
        string note_text
        string visible_to
    }

    STAGEDQUESTION {
        int id PK
        int event_id FK
        int question_id FK
        datetime staged_at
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