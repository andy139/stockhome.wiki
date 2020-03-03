# **`users`**

| column_name       | datatype | detail                   |
|-------------------|----------|-----------------------   |
| `id`              | integer  | not null, primary key    |
| `fname`           | string   | not null                 |
| `lname`           | string   | not null                 |
| `email`           | string   | not null, indexed, unique|
| `zipcode`         | integer  | optional                |
| `account_type`    | string   | optional                |
| `phone_number`    | integer  | optional                |
| `password_digest` | string   | not null                 |
| `session_token`   | string   | not null, indexed, unique|
| `created_at`      | datetime | not null                 |
| `updated_at`      | datetime | not null                 |
* index on `email, session_token`

# **`properties`**

| column_name        | datatype | detail                |
|--------------------|----------|-----------------------|
| `id`               | integer  | not null, primary key |
| `address`          | string   | not null, unique      |
| `latitude`         | float    | not null              |
| `longitude`        | float    | not null              |
| `property_type`    | string   | not null              |
| `city`             | string   | not null              |
| `state`            | string   | not null, indexed     |
| `zipcode`          | integer  | not null              |
| `bedrooms`         | integer  | not null, indexed     |
| `open_house_price` | integer  | not null, indexed     |
| `rent`             | integer  | not null              |
| `year_built`       | integer  | not null              |
| `sqft`             | integer  | not null              |
| `minimal_repairs`  | boolean  | not null              |
| `open_house`       | boolean  | not null              |
| `annualized_return`     | float    | not null         |
| `cap_rate`              | float    | not null         |
| `gross_yield`           | float    | not null         |
| `cash_flow`             | integer  | not null         |
| `appreciation`          | float    | not null         |
| `neighborhood_rating`   | integer  | not null         |
| `average_school_rating` | integer  | not null         |
| `acres`             | integer  | not null, indexed    |
| `amt_of_horses`             | integer  | not null, indexed     |
| `occupancy`             | string  | optional          |
| `created_at`       | datetime | not null              |
| `updated_at`       | datetime | not null              |

* index on `state, bedrooms, open_house_price, amt_of_hourses`

# **`carts`**

| column_name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `house_id`    | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* index on `house_id, user_id`
* `user_id` references users
* `house_id` references properties

# **`saved`**

| column_name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `house_id `   | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* index on `house_id, user_id`
* `user_id` references users
* `house_id` references properties