# **`users`**

| column_name       | datatype | detail                   |
|-------------------|----------|-----------------------   |
| `id`              | integer  | not null, primary key    |
| `fname`           | string   | not null                 |
| `lname`           | string   | not null                 |
| `email`           | string   | not null, indexed, unique|
| `zipcode`         | integer  | not null                 |
| `account_type`    | string   | not null                 |
| `phone_number`    | integer  | not null                 |
| `password_digest` | string   | not null                 |
| `session_token`   | string   | not null, indexed, unique|
| `created_at`      | datetime | not null                 |
| `updated_at`      | datetime | not null                 |
* index on `email, session_token, unique: true`
* `users` has one `cart`
* `users` has many `saved_houses`

# **`houses`**

| column_name        | datatype | detail                |
|--------------------|----------|-----------------------|
| `id`               | integer  | not null, primary key |
| `address`          | string   | not null, unique      |
| `latitude`         | float    | not null              |
| `longitude`        | float    | not null              |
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
| `annualized_return`     | float    | not null                       |
| `cap_rate`              | float    | not null                       |
| `gross_yield`           | float    | not null                       |
| `cash_flow`             | integer  | not null                       |
| `appreciation`          | float    | not null                       |
| `neighborhood_rating`   | integer  | not null                       |
| `average_school_rating` | integer  | not null                       |
| `occupancy`             | string  | optional                    |
| `created_at`       | datetime | not null              |
| `updated_at`       | datetime | not null              |


* index on `state, bedrooms, open_house_price`

# **`equestrians`**

| column_name        | datatype | detail                |
|--------------------|----------|-----------------------|
| `id`               | integer  | not null, primary key |
| `address`          | string   | not null, unique      |
| `latitude`         | float    | not null              |
| `longitude`        | float    | not null              |
| `city`             | string   | not null              |
| `state`            | string   | not null, indexed     |
| `zipcode`          | integer  | not null              |
| `bedrooms`         | integer  | not null, indexed     |
| `total_price` | integer  | not null, indexed     |
| `rent`             | integer  | not null              |
| `amt_of_horses`    | integer  | not null, indexed     |
| `year_built`       | integer  | not null              |
| `acres`             | integer  | not null, indexed    |
| `net_income`             | integer  | not null              |
| `monthly_total`             | integer  | not null              |
| `monthly_avg`             | integer  | not null              |
| `levered_irr`             | float  | not null              |
| `annualized_return`     | float    | not null                       |
| `cap_rate`              | float    | not null                       |
| `gross_yield`           | float    | not null                       |
| `cash_flow`             | integer  | not null                       |
| `appreciation`          | float    | not null                       |
| `neighborhood_rating`   | integer  | not null                       |
| `average_school_rating` | integer  | not null                       |
| `occupancy`             | string  | optional                    |
| `created_at`       | datetime | not null              |
| `updated_at`       | datetime | not null              |

* index on `state, bedrooms, total_price, acres, amt_of_hourses`

# **`carts`**

| column_name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `house_id`    | integer  | not null, indexed, foreign key |
| `equestrian_id`    | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* `carts` belongs to `users`
* `carts` has many `houses`
* `carts` has many `equestrians`


# **`saved`**

| column_name | datatype | details                        |
|-------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `house_id `   | integer  | not null, indexed, foreign key |
| `equestrian_id `   | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* `saved` belongs to `users`
* `saved` has many `houses`
* `saved` has many `equestrians`