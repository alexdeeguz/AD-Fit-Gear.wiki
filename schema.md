# Database Schema


## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |

## Cart Items

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| product_id  | integer   | not null              |
| cart_id     | integer   | not null              |
| quantity    | integer   | not null              |

## Carts

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
| id          | integer   | not null, primary key |
| user_id  | integer   | not null              |

## Products 

| column name | data type |       details         |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| price       | float     | not null              |
| description | string    |                       |
| category_id | integer   | not null              |

## Categories

| column name | data type |       details         |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |

## Reviews

| column name | data type |       details         |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| rating      | integer   | not null              |
| body        | string    |                       |
| user_id     | integer   | not null              |
| product_id  | integer   | not null              |





