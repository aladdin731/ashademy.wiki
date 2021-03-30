## Users
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `username`        | string    | not null, unique               |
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
| `course_name` | string    | not null                       |
| `tech`        | string    | not null                       |
| `description` | text      |                                |
| `mentor_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `mentor_id` references `users`
* index on `mentor_id`

## Requests
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `course_id`  | integer   | not null, foreign key          |
| `start_time` | datetime  | not null                       |
| `end_time`   | datetime  | not null                       |
| `mentee_id`  | integer   | not null, foreign key          |
| `status`     | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `mentee_id` references `users`
* `course_id` references `courses`

## Review
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `reviewer_id` | integer   | not null, foreign key         |
| `course_id`   | integer   | not null, foreign key          |
| `body`        | text      | not null                       |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `reviewer_id` references `users`
* `course_id` references `courses`

## Conversations
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `mentee_id`  | integer   | not null, foreign key          |
| `mentor_id`  | integer   | not null, foreign key          |
| `content`       | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `mentee_id` references `users`
* `mentor_id` references `users`



![](file:///Users/linyuan/Desktop/Screen%20Shot%202021-03-29%20at%2010.02.42%20PM.png)