# **`users`**

| column_name       | datatype | detail                   |
|-------------------|----------|-----------------------   |
| `id`              | integer  | not null, primary key    |
| `fname`           | string   | not null                 |
| `lname`           | string   | not null                 |
| `email`           | string   | not null, indexed, unique|
| `zipcode`         | integer  | not null                 |
| `account_type`    | string   | optional                 |
| `phone_number`    | integer  | optional                 |
| `password_digest` | string   | not null                 |
| `session_token`   | string   | not null, indexed, unique|
| `created_at`      | datetime | not null                 |
| `updated_at`      | datetime | not null                 |

* index on `email, session_token, unique: true`
* `users` has_many `houses` in `cart`


# **`houses`**
| column_name   | datatype | detail                |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `name`        | string   | not null, index       |
| `address`     | string   | not null, unique      |
| `city`        | string   | not null, index       |
| `state`       | string   | not null              |
| `zipcode`     | integer  | not null              |

