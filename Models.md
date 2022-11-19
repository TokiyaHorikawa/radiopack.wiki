## モデル設計

ER図


```mermaid
erDiagram

users ||--o{ posts: ""
users ||--o{ comments: ""
channels ||--o{ contents: ""
contents ||--o{ posts: ""
posts ||--o{ comments: ""
posts }o--o{ post_tags: ""
tags }o--o{ post_tags: ""

users {
  integer id PK
  string name
}

channels {
  integer id PK
  string title
  string description
  string url
}

contents {
  integer id PK
  string title
  string url
  integer channel_id FK
}

posts {
  integer id PK
  string title
  string description
  integer content_id FK
  integer user_id FK
}

comments {
  integer id PK
  string coment
  integer user_id FK
  integer post_id FK
}

post_tags {
  integer post_id
  integer tag_id
}

tags {
  integer id PK
  string name
}
```