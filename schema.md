# Postgres Database Schema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :reservations`
* `has_many :reviews, through: reservations`

## `restaurants`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `name`            | string        | not null, indexed         |
| `description`     | text          | not null                  |
| `cuisine`         | string        | not null, indexed         |
| `expense`         | string        | not null, indexed         |
| `price_range`     | string        | not null                  |
| `neighborhood`    | string        | not null, indexed         |
| `address`         | string        | not null                  |
| `phone`           | string        | not null                  |
| `website_url`     | string        |                           |
| `lat`             | float         | not null                  |
| `long`            | float         | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `name`
* index on `cuisine`
* index on `expense`
* index on `neighborhood`
* `has_many :reservations`

## `reservations`

| **column name**  | **data type** | **details**                    |
|------------------|---------------|--------------------------------|
| `id`             | bigint        | not null, primary key          |
| `confirmed_guest`| integer       | not null, indexed, foreign key |
| `restaurant_id`  | integer       | not null, indexed, foreign key |
| `party_size`     | integer       | not null                       |
| `date`           | date          | not null                       |
| `time`           | time          | not null                       |
| `occasion`       | string        |                                |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |
* index on `confirmed_guest`
* index on `restaurant_id`
* `belongs_to :confirmed_guest`
* `belongs_to :restaurant`

## `reviews`

| **column name**  | **data type** | **details**                    |
|------------------|---------------|--------------------------------|
| `id`             | bigint        | not null, primary key          |
| `overall_rating` | integer       | not null, indexed              |
| `food_rating`    | integer       | not null                       |
| `service_rating` | integer       | not null                       |
| `ambiance_rating`| integer       | not null                       |
| `value_rating`   | integer       | not null                       |
| `body`           | text          |                                |
| `reservation_id` | integer       | not null, indexed, foreign key |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |