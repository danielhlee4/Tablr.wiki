# Postgres Database Schema

## `users`

| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `email`           | string        | not null, indexed, unique |
| `phone_number`    | string        | not null, indexed, unique |
| `display_name`    | string        |                           |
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
| `image_url`       | string        | not null                  |
| `url`             | string        | not null                  |
| `description`     | text          | not null                  |
| `cuisine`         | string        | not null, indexed         |
| `location`        | string        | not null, indexed         |
| `price_range`     | integer       | not null, indexed         |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |


## `reservations`

| **column name**  | **data type** | **details**                    |
|------------------|---------------|--------------------------------|
| `id`             | bigint        | not null, primary key          |
| `user_id`        | integer       | not null                       |
| `restaurant_id   | integer       | not null                       |
| `party_size`     | integer       | not null                       |
| `date`           | date          | not null                       |
| `time`           | time          |                                |
| `occasion`       | string        | not null                       |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |

## `reviews`

| **column name**  | **data type** | **details**                    |
|------------------|---------------|--------------------------------|
| `id`             | bigint        | not null, primary key          |
| `overall`        | integer       | not null                       |
| `food`           | integer       | not null                       |
| `service`        | integer       | not null                       |
| `ambiance`       | integer       | not null                       |
| `value`          | integer       | not null                       |
| `body`           | text          |                                |
| `reservation_id` | integer       | not null, indexed, foreign key |
| `created_at`     | datetime      | not null                       |
| `updated_at`     | datetime      | not null                       |