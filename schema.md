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

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

**reviews**
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `book_id`         |  integer  | not null, foreign key     |
| `user_id`         |  integer  | not null, foreign key     |
| `star_rating`     |  integer  | not null                  |
| `body`            |  string   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `book_id, unique: true`

**books**
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `title`           |  string   | not null                  |
| `date_published`  |  datetime | not null                  |
| `author`          |  string   | not null                  |
| `body`            |  string   | not null                  |
| `isbn`            |  integer  | not null                  |
| `date_read`       | datetime  |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `isbn, unique: true`

**user_books**
| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `book_id`         |  integer  | not null, foreign key     |
| `user_id`         |  integer  | not null, foreign key     |
| `reviewed?`       |  boolean  | not null, default false   |
| `read?`           |  boolean  | not null, default false   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |