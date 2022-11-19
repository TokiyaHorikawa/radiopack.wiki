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
  string id
  string name
}

channels {
  string id
  string title
  string url
}

contents {
  string id
  string title
  string url
  string channel_id
}

posts {
  string id
  string title
  string description
  string content_id
  string user_id
}

comments {
  string id
  string coment
  string user_id
  string post_id
  string tag_id
}

tags {
  string id
  string name
}
```