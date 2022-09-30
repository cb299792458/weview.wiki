# Postgres Database Schema

## `users`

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
- `has_many videos`
- `has_many comments`
- `has_many replies`
- `has_many hands`

## `videos`

| column name    | data type | details                        |
| :------------- | :-------: | :----------------------------- |
| `id`           |  integer  | not null, primary key          |
| `uploader_id`  |  integer  | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- `uploader_id` references `users`
- index on `author_id`
- `belongs_to author`

## `comments`

| column name   | data type | details               |
| :------------ | :-------: | :-------------------- |
| `id`          |  integer  | not null, primary key |
| `commenter_id`|  integer  | not null, foreign key |
| `video_id`    |  integer  | not null, foreign key |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `replies`

| column name   | data type | details               |
| :------------ | :-------: | :-------------------- |
| `id`          |  integer  | not null, primary key |
| `commenter_id`|  integer  | not null, foreign key |
| `video_id`    |  integer  | not null, foreign key |
| `parent_id`   |  integer  | not null, foreign key |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `hands`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
