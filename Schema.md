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
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## Courses
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, indexed, primary key |
| `course_name` | string    | not null                       |
| `tech`        | string    | not null                       |
| `description` | text      |                                |
| `mentor_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `mentor_id` references `users`
* index on `mentor_id`