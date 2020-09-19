# Database Schema

## `users`
| column name            | data type             | details                |
|------------------------|-----------------------|------------------------|
| `id`                   | number                | not null, primary key  |
| `full_name`            | string                | not null               |
| `email`                | string                | not null               |
| `password`             | string                | not null               |
| `boards`               | Schema.Types.ObjectId |          ref: "boards" |
| `created_at`           | date                  | not null               |

## `boards`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `name`                 | string    | not null, indexed         |
| `columns`              | Schema.Types.ObjectId |ref: "columns" |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |

## `columns`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `name`                 | string    | not null, indexed         |
| `tasks`                | Schema.Types.ObjectId |  ref: "tasks" |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |

## `tasks`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `name`                 | string    | not null, indexed         |
| `description`          | string    |                           |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |




