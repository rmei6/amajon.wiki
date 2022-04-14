## `users`
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |

## `products`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `description` | string    | not null              |
| `department`  | string    | not null              |
| `price`       | integer   | not null              |

## `cart`
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `product_id` | integer   | not null, indexed     |
| `quantity`   | integer   | not null              |

## `reviews`
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `product_id` | integer   | not null, indexed     |
| `body`       | text      | not null              |
| `rating`     | integer   | not null              |
| `created at` | datetime  | not null              |
| `updated at` | datetime  | not null              |