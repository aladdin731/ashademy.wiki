## Users
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, indexed, primary key |
| `username`        | string    | not null, unique               |
| `email`           | string    | not null, unique               |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique               |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |