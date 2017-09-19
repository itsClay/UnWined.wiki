TODO: Database Schema

## `users`

| column name   | data type     | details      |
| ------------- |:-------------:| ---------------------:|
| id            | integer       | not null, primary key |
| username      | string        | not null, indexed     |
| password_digest | string      | not null              |
| session_token | string | not null, unique, indexed |
| created_at | string | not null |
| updated_at | string | not null |

## `wines`

| column name   | data type     | details      |
| ------------- |:-------------:| ---------------------:|
| id            | integer       | not null, primary key |
| name      | string        | not null, indexed     |
| vineyard | string | not null|
| type | string | not null |
| location | string | not null |
| year | integer | not null|
| created_at | string | not null |
| updated_at | string | not null |

## `reviews`

| column name   | data type     | details      |
| ------------- |:-------------:| ---------------------:|
| id            | integer       | not null, primary key |
| rating | integer | not null|
| comment | string| not null |
| wine_id | integer | not null, indexed, foreign key|
| user_id | integer | not null, indexed, foreign key|
| created_at | string | not null |
| updated_at | string | not null |

- `user_id` references `users`
- `wine_id` references `wines`
- index on `user_id` and `wine_id`, both `unique: true`
