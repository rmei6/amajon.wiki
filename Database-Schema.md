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

* index on `name`
* index on `email, unique:true`
* index on `session_token, unique:true`
* `has_many reviews`
* `has_one cart`

## `products`
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed              |
| `description`     | string    | not null                       |
| `department_id`   | integer    | not null, index, foreign key   |
| `price`           | float     | not null                       |
| `created at`      | datetime  | not null                       |
| `updated at`      | datetime  | not null                       |

* index on `name`
* index on `description_id` 
* `has_many reviews`
* `belongs_to department`

## `departments`
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |

* `has_many products`

## `cart`
| Column Name  | Data Type | Details                            |
|--------------|-----------|------------------------------------|
| `id`         | integer   | not null, primary key              |
| `user_id`    | integer   | not null, indexed, foreign key     |
| `product_id` | integer   | not null, indexed, foreign key     |
| `quantity`   | integer   | not null                           |
| `created at` | datetime  | not null                           |
| `updated at` | datetime  | not null                           |

* `user_id` references `users`
* `product_id` references `products`
* index on `user_id`
* index on `product_id`
* index on `[:user_id,:product_id], unique:true`
* `belongs_to user`

## `reviews`
| Column Name  | Data Type | Details                            |
|--------------|-----------|------------------------------------|
| `id`         | integer   | not null, primary key              |
| `user_id`    | integer   | not null, indexed, foreign key     |
| `product_id` | integer   | not null, indexed, foreign key     |
| `body`       | text      | not null                           |
| `rating`     | integer   | not null                           |
| `created at` | datetime  | not null                           |
| `updated at` | datetime  | not null                           |

* `user_id` references `users`
* `product_id` references `products`
* index on `user_id`
* index on `product_id`
* index on `[:user_id,:product_id], unique:true`
* `belongs_to user`
* `belongs_to product`
