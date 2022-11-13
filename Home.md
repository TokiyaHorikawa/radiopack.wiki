Welcome to the radiopack wiki!

## サービス

ここで検討している
https://github.com/TokiyaHorikawa/radiopack/issues/5

## モデル

```mermaid
erDiagram

users ||--o{ posts: ""
contents ||--o{ posts: ""
posts ||--o{ comments: ""
users ||--o{ comments: ""

users {
  string id
  string name
}

contents {
  string id
  string title
  string url
}

posts {
  string id
  string title
  string content_id
  string user_id
}

comments {
  string id
  string coment
  string user_id
  string post_id
}
```