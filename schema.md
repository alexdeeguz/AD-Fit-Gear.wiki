# Database Schema


## `users`
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `cart_items`

| column_name | data_type |        details        |
|:-----------:|:---------:|:---------------------:|
| `id`          | integer   | not null, primary key |
| `product_id`  | integer   | not null              |
| `cart_id`     | integer   | not null              |
| `size`        | string    |                       |
| `quantity`    | integer   | not null              |

* `product_id` references `products`
* `cart_id` references `carts`

## `carts`

| column_name | data_type |        details        |
|:-----------:|:---------:|:---------------------:|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null              |

* `user_id` references `users`

## `products` 

| column_name | data_type |       details         |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `price`       | float     | not null              |
| `description` | string    |                       |
| `category_id` | integer   | not null              |

* `category_id` references `categories`

## `categories`

| column_name | data_type |       details         |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |

## `reviews`

| column_name | data_type |       details         |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `rating`      | integer   | not null              |
| `body`        | string    |                       |
| `user_id`     | integer   | not null              |
| `product_id`  | integer   | not null              |

* `user_id` references `users`
* `product_id` references `products`





