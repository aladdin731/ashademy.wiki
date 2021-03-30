AShademy, a Couchsurfing clone, is an application for who is already or wants to be a software engineer to find mentors or teach others. 

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `mentee_id`  | integer   | not null, foreign key          |
| `mentor_id`  | integer   | not null, foreign key          |
| `body`       | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |