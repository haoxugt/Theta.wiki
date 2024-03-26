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
| user_id     | integer   | not null, foreign key |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `user_id` references `users` table


## `stocks`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | varchar   | not null              |
| code         | varchar   | not null              |
| shares       | integer   | not null              |
| high_52wk    | float     | not null              |
| low_52wk     | float     | not null              |
| market_cap   | float     | not null              |
| pe_ratio     | float     | not null              |
| high_today   | float     | not null              |
| low_today    | float     | not null              |
| open_price   | float     | not null              |
| volume       | float     | not null              |
| portfolio_id | float     | not null              |



* `portfolio_id` references `portfolios` table


## `likes`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| song_id     | integer   | not null, foreign key |

* `user_id` references `users` table
* `song_id` references `songs` table


<!-- ## `playlists`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| playlist_name| varchar  | not null              |
| creator_id  | integer   | not null, foreign key |
| song_id     | integer   | not null, foreign key |
| created-at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `creator_id` references `users` table
* `song_id` references `songs` table -->











[Database schema]: https://github.com/haoxugt/Theta/blob/dev/docs/images/Theta.png