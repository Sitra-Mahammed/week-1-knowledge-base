# Knowledge Base ERD

```mermaid
erDiagram
    users ||--o{ documents : creates
    categories ||--o{ documents : contains
    documents ||--o{ document_tags : has
    tags ||--o{ document_tags : labels

    users {
        serial id PK
        varchar name
        varchar email UK
        timestamp created_at
    }
    categories {
        serial id PK
        varchar name UK
        text description
    }
    documents {
        serial id PK
        int user_id FK
        int category_id FK
        varchar title
        text content
        timestamp created_at
        timestamp updated_at
    }
    tags {
        serial id PK
        varchar name UK
    }
    document_tags {
        int document_id PK, FK
        int tag_id PK, FK
    }
```
## Cardinality
- users to documents: one-to-many
- categories to documents: one-to-many
- documents to tags: many-to-many, through document_tags
