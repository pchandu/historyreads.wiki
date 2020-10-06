## Postgres Database Schema
**users**
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

**review**
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `book_id`         |  integer  | not null, primary key     |
| `user_id`         |  integer  | not null                  |
| `star_rating`     |  integer  | not null                  |
| `body`            |  string   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

**books**
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `date_published`  |  integer  | not null                  |
| `author`          |  string   | not null                  |
| `body`            |  string   | not null                  |
| `ISBN`            |  string   | not null                  |
| `date_read`       | datetime  |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |