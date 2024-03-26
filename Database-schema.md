# Database schema
![Database schema]


## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | varchar   | not null, unique          |
| email       | varchar   | not null, unique          |
| password    | varchar   | not null                  |
| first_name  | varchar   | not null                  |
| last_name   | varchar   | not null                  |
| created-at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `portfolios`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | varchar   | not null              |
| cash        | float     | not null              |
| **user_id**     | integer   | not null, foreign key |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `user_id` references `users` table


## `stocks`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| name             | varchar   | not null              |
| code             | varchar   | not null              |
| shares           | integer   | not null              |
| high_52wk        | float     | not null              |
| low_52wk         | float     | not null              |
| market_cap       | float     | not null              |
| pe_ratio         | float     | not null              |
| high_today       | float     | not null              |
| low_today        | float     | not null              |
| open_price       | float     | not null              |
| volume           | float     | not null              |
| **portfolio_id** | float     | not null              |


* `portfolio_id` references `portfolios` table


## `market_orders`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| **stock_id**     | integer   | not null, foreign key |
| **portfolio_id** | integer   | not null, foreign key |
| shares           | integer   | not null              |
| created-at       | datetime  | not null              |

* `stock_id` references `stocks` table
* `portfolio_id` references `portfolios` table

## `limit_orders`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| **stock_id**     | integer   | not null, foreign key |
| **portfolio_id** | integer   | not null, foreign key |
| shares           | integer   | not null              |
| limit_price      | float     | not null              |
| *trading_type*   | integer   | not null              |
| *expiration*     | timestamp | not null              |
| pending          | bool      | not null              |
| created-at       | datetime  | not null              |

* `stock_id` references `stocks` table
* `portfolio_id` references `portfolios` table
* `trading_type = 1` refers to *day* trade, so `expiration` will be closing time of the current day;
  `trading_type = 2` refers to *good untill canceled* trade, so `expiration` will be up to 90 days from the current day;

## `watchlists`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | varchar   | not null              |
| **stock_id** | integer   | not null, foreign key |
| created-at   | datetime  | not null              |
| updated-at   | datetime  | not null              |

* `stock_id` references `stocks` table












[Database schema]: https://github.com/haoxugt/Theta/blob/dev/docs/images/Theta.png