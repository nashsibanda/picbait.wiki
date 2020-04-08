# Database Schema

## `users`

| column name       | data type | details                   |
| ----------------- | --------- | ------------------------- |
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `slug`            | string    | not null, indexed, unique |
| `bio`             | string    | can be null               |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `posts`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `description` | string    | can be null                    |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `locations`

| column name         | data type | details               |
| ------------------- | --------- | --------------------- |
| `id`                | integer   | not null, primary key |
| `name`              | string    | not null              |
| `address`           | string    | can be null           |
| `lat`               | float     | not null              |
| `lng`               | float     | not null              |
| `type`              | string    | not null              |
| `parent_comment_id` | integer   | can be null           |
| `created_at`        | datetime  | not null              |
| `updated_at`        | datetime  | not null              |

## `location_taggings`

| column name   | data type | details                                |
| ------------- | --------- | -------------------------------------- |
| `id`          | integer   | not null, primary key                  |
| `location_id` | integer   | not null, indexed, foreign key         |
| `post_id`     | integer   | not null, indexed, foreign key, unique |
| `created_at`  | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

## `comments`

| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `post_id`           | integer   | not null, indexed, foreign key |
| `commenter_id`      | integer   | not null, indexed, foreign key |
| `body`              | string    | not null                       |
| `parent_comment_id` | integer   | can be null                    |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

## `likes`

| column name     | data type | details                        |
| --------------- | --------- | ------------------------------ |
| `id`            | integer   | not null, primary key          |
| `liker_id`      | integer   | not null, foreign key          |
| `likeable_id`   | integer   | not null, indexed, foreign key |
| `likeable_type` | string    | not null                       |
| `value`         | integer   | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

## `direct_messages`

| column name    | data type | details                        |
| -------------- | --------- | ------------------------------ |
| `id`           | integer   | not null, primary key          |
| `sender_id`    | integer   | not null, indexed, foreign key |
| `recipient_id` | integer   | not null, indexed, foreign key |
| `body`         | text      | not null                       |
| `deleted`      | boolean   | not null, default false        |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

## `tags`

| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| `id`         | integer   | not null, primary key |
| `name`       | text      | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `taggings`

| column name  | data type | details                        |
| ------------ | --------- | ------------------------------ |
| `id`         | integer   | not null, primary key          |
| `tag_id`     | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

## `follows`

| column name   | data type | details                        |
| ------------- | --------- | ------------------------------ |
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followee_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `active_storage`

`Auto-generated tables`
