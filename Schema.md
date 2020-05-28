# Database Schema

*** not-null constraints placed unless otherwise noted ***

### Users

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | integer    | primary key          |
| username        | string     | indexed, unique      |
| email_address   | string     | ***                  |
| password_digest | string     | ***                  |
| session_token   | string     | indexed              |
| created_at      | datetime   | ***                  |
| updated_at      | datetime   | ***                  |


### Videos

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | integer    | primary key          |
| title           | string     | ***                  |
| description     | string     | ***                  |
| creator_id      | integer    | indexed              |
| view_count      | integer    | indexed              |
| _playlist_id_   | _string_   | allow null           |
| created_at      | datetime   | ***                  |
| updated_at      | datetime   | ***                  |


### Comments

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | integer    | primary key          |
| body            | string     | ***                  |
| video_id        | integer    | indexed              |
| author_id       | integer    | indexed              |
| created_at      | datetime   | ***                  |
| updated_at      | datetime   | ***                  |


### Likes

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | integer    | primary key          |
| likeable_type   | references | polymorphic          |
| likeable_id     | references | polymorphic; indexed |
| liker_id        | integer    | indexed              |
| created_at      | datetime   | ***                  |
| updated_at      | datetime   | ***                  |