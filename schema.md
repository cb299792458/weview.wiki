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
- `has_many likes`
- `has_many raises`
- `has_many thumbs`
- `has_many wais`
- `has_many boos`

## `videos`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `uploader_id` | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `video_url`   | string    | not null                       |
| `description` | text      | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- index on `uploader_id`
- `uploader_id` references `users`
- `belongs_to uploader`
- `has_many comments`
- `has_many children`

## `comments`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `commenter_id` | integer   | not null, foreign key |
| `video_id`     | integer   | not null, foreign key |
| `timestamp`    | integer   | not null              |
| `parent_id`    | integer   | foreign key           |
| `body`         | text      | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

- index on `video_id`
- `belongs_to commenter`
- `belongs_to video`
- `belongs_to parent` (optional parent comment)

## `likes`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| video_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- index on `video_id`
- `belongs_to user`
- `belongs_to video`

## `raises`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| comment_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- index on `comment_id`, uniqueness: { scope: :user_id }
- `belongs_to comment`
- `belongs_to user`

## `thumbs`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| comment_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- index on `comment_id`, uniqueness: { scope: :user_id }
- `belongs_to comment`
- `belongs_to user`

## `wais`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| comment_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- index on `comment_id`, uniqueness: { scope: :user_id }
- `belongs_to comment`
- `belongs_to user`

## `boos`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| comment_id  | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- index on `comment_id`, uniqueness: { scope: :user_id }
- `belongs_to comment`
- `belongs_to user`