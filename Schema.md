# Database Schema

*** not null constraints placed unless otherwise noted ***

### Users

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | integer    | primary key          |
| username        | string     | indexed, unique      |
| email address   | string     | ***                  |
| password digest | string     | ***                  |
| session token   | string     | indexed              |


### Videos

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | int        | primary key          |
| title           | string     | ***                  |
| url             | string     | unique, indexed      |
| creator id      | integer    | indexed              |
| created at      | datetime   | indexed              |
| _playlist id_   | _string_   | ***                  |
| _num likes_     | _integer_  | ***                  |
| _num dislikes_  | _integer_  | ***                  |
| _ratio_         | _string_   | ***                  |


### Comments

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | int        | primary key          |
| body            | string     | ***                  |
| video id        | integer    | indexed              |
| author id       | integer    | indexed              |
| _num likes_     | _integer_  | ***                  |
| _num dislikes_  | _integer_  | ***                  |
| _ratio_         | _string_   | ***                  |


### Likes

| Column          | Datatype   |additional information|
| :---            |    :----:  |         ---:         |
| id              | int        | primary key          |
| like type       | string     |_'like'/'dislike'_; allow null|
| like concerns   | string     |_'comment'/'video'_; allow null|
| video id        | integer    | indexed              |
| comment id      | integer    | indexed              |
| liker id        | integer    | indexed              |