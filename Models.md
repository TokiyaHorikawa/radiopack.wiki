## モデル設計

ER図


```mermaid
erDiagram

users ||--o{ posts: ""
users ||--o{ comments: ""
channels ||--o{ contents: ""
contents ||--o{ posts: ""
posts ||--o{ comments: ""
posts }o--o{ tags: ""

users {
  string id PK
  string name
}

channels {
  string id PK
  string title
  string description
  string url
}

contents {
  string id PK
  string title
  string url
  string channel_id FK
}

posts {
  string id PK
  string title
  string description
  string content_id FK
  string user_id FK
}

comments {
  string id PK
  string coment
  string user_id FK
  string post_id FK
  string tag_id FK
}

tags {
  string id PK
  string name
}
```