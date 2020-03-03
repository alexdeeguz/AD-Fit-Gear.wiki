# Database Schema


## `Users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `Cart Items`

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| `id`          | integer   | not null, primary key |
| `product_id`  | integer   | not null              |
| `cart_id`     | integer   | not null              |
| `size`        | string    |                       |
| `quantity`    | integer   | not null              |

* `product_id` references `products`
* `cart_id` references `carts`

## `Carts`

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null              |

* `user_id` references `users`

## `Products` 

| column name | data type |       details         |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `price`       | float     | not null              |
| `description` | string    |                       |
| `category_id` | integer   | not null              |

* `category_id` references `categories`

## `Categories`

| column name | data type |       details         |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |

## `Reviews`

| column name | data type |       details         |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `rating`      | integer   | not null              |
| `body`        | string    |                       |
| `user_id`     | integer   | not null              |
| `product_id`  | integer   | not null              |

* `user_id` references `users`
* `product_id` references `products`





