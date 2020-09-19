# Database Schema

## `users`
| column name            | data type             | details                |
|------------------------|-----------------------|------------------------|
| `id`                   | number                | not null, primary key  |
| `full_name`            | string                | not null               |
| `email`                | string                | not null               |
| `password`             | string                | not null               |
| `board_id`             | Schema.Types.ObjectId | not null, ref: "boards" |
| `created_at`           | date                  | not null               |

## `boards`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `name`                 | string    | not null, indexed         |
| `column_id`            | Schema.Types.ObjectId | not null, ref: "columns" |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |

## `columns`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `name`                 | string    | not null, indexed         |
| `task_id`              | Schema.Types.ObjectId | not null, ref: "tasks" |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |

## `tasks`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `name`                 | string    | not null, indexed         |
| `description`          | string    | not null, indexed         |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |




