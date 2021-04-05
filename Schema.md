## `users`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `username`        | string    | not null, unique               |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, unique               |
| `image_url`       | string    |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `courses`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `course_name` | string    | not null                       |
| `type`        | string    | not null                       |
| `description` | text      |                                |
| `mentor_id`   | integer   | not null, indexed, foreign key |
| `image_url`   | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `mentor_id` references `users`
* index on `mentor_id`

## `requests`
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

## `reviews`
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

## `conversations`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `mentee_id`  | integer   | not null, foreign key          |
| `mentor_id`  | integer   | not null, foreign key          |
| `content`    | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `mentee_id` references `users`
* `mentor_id` references `users`

## `messages`
| column name     | data type | detail                |
|-----------------|-----------|-----------------------|
| body            | text      | not null              |
| conversation_id | integer   | not null, foreign key |

* `conversation_id` references `conversations`

## `tags`
| column name | data type | detail  |
|-------------|-----------|---------|
| tag_name    | string    | not null|


## `courses_tags`
| column name | data type | detail                 |
|-------------|-----------|------------------------|
| tag_id      | integer   | not null, foreign key  |
| course_id   | integer   | not null, foreign key  |

* `course_id` references `courses`
* `tag_id` references `tags`




