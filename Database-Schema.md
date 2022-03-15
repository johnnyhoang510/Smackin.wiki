## `Users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`     | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `zip_code`        | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* has_many: `reviews`

## `Businesses`

| Column Name  | Data Type | Details                   |
|--------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `name`        | string    | not null, unique, indexed |
| `address`      | string    | not null, unique          |
| `city`         | string    | not null                  |
| `state`        | string    | not null                  |
| `zip code`     | string    | not null                  |
| `phone_number` | string    | not null                  |
| `category`     | string    | not null                  |
| `website`      | string    |                           |
| `lat`          | decimal   | not null (latitude)       |
| `long`         | decimal   | not null (longitude)      |
| `price`        | string    |                           |
| `hours`        | string    |                           |
| `created_at`   | datetime  | not null                  |
| `updated_at`   | datetime  | not null                  |

* index on `name, unique: true`
* has many: `reviews`


## `Reviews`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `rating`      | integer   | not null                       |
| `body`        | string    | not null                       |
| `user_id`     | integer   | not null, foreign key, indexed |
| `business_id` | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `[:user_id, :business_id]`
* `user_id` references `users`
* `business_id` references `businesses`
* belongs_to: `user`
* belongs_to: `business`