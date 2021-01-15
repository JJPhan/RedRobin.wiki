# Postgres Database Schema

## `users` 
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email_address   | string    | not null, unique, indexed |
| password_digest | string    | not null                  |
| buying_power    | integer   |                           |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `email_address`, `unique: true`
* index on `session_token`, `unique: true`

## `holdings`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key           |
| user_id        | integer   | not null, foreign key , indexed |
| stock_symbol   | integer   | not null, foreign key , indexed |
| quantity       | integer   | not null                        |
| purchase_price | integer   | not null                        |

* index on `user_id`
* `user_id` references `users`
* index on `stock_symbol`
* `stock_symbol` references `stocks`

##  `watchlists`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null              |
| user_id      | integer   | not null, indexed     |
| stock_symbol | integer   | not null, indexed     |

* index on `user_id`
* `user_id` references `users`
* index on `stock_symbol`
* `stock_symbol` references `stocks`

## `stocks`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| exchange      | string    | not null              |
| symbol        | string    | not null              |
| name          | string    | null false            |
| price         | decimal   | precision 7, scale 2  |
| marketcap     | string    |                       |
| ipo           | string    |                       |
| sector        | string    |                       |
| industry      | string    |                       |
| summary_quote | string    |                       |
* index on `symbol` 