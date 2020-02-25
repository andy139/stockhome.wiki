# **`users`**

| column_name       | datatype | detail                |
|-------------------|----------|-----------------------|
| `id`              | integer  | not null, primary key |
| `fname`           | string   | not null              |
| `lname`           | string   | not null              |
| `email`           | string   | not null, unique      |
| `zipcode`         | integer  | not null              |
| `account_type`        | string  | optional              |
| `birth_month`     | integer  | optional              |
| `birth_day`       | integer  | optional              |
| `birth_year`      | integer  | optional              |
| `password_digest` | string   | not null              |
| `session_token`   | string   | not null              |
* index on `email, session_token, unique: true`
* `users` has_many `reviews, marks`