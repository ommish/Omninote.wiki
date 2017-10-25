# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `notebooks`
| column name          | data type | details                          |
|:---------------------|:---------:|:---------------------------------|
| `id`                 | integer   | not null, primary key            |
| `title`              | string    | not null, unique (scope user_id) |
| `user_id`            | integer   | not null, indexed, foreign key   |
| `created_at`         | datetime  | not null                         |
| `updated_at`         | datetime  | not null                         |

## `notes`
| column name       | data type | details                                 |
|:------------------|:---------:|:----------------------------------------|
| `id`              | integer   | not null, primary key                   |
| `notebook_id`     | integer   | not null, indexed, foreign key          |
| `title`           | string    | not null, unique (scope of notebook_id) |
| `body `           | text      | not null                                |
| `created_at`      | datetime  | not null                                |
| `updated_at`      | datetime  | not null                                |

## `tags`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null, unique               |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

## `taggings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `tag_id`             | integer   | not null, indexed, foreign key |
| `note_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
+ index on `[:tag_id, :note_id], unique: true`
