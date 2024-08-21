[DB Schema Link] (https://dbdiagram.io/e/66c53954a346f9518c9e5b36/66c5428fa346f9518c9ed196)

## `Users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| id                | integer   | not null, primary key     |
| first_name        | string    | not null                  |
| email             | string    | not null, unique          |
| hashed_password   | string    | not null                  |
| created_at        | timestamp | not null                   |
| updated_at        | timestamp | not null                   |

* `Users` has many `Budgets` associations
* `Users` has many `Sources` associations
* `Users` has many `Expenses` associations
* `Users` has many `Goals` associations
* `Users` has many `Boards` associations
* `Users` has many `Bookmarks` associations

## `Budgets`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| income      | integer   | not null              |
| expenses    | integer   | not null              |
| goals       | integer   | not null              |
| start_date  | timestamp | not null              |
| end_date    | timestamp | not null              |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |

* `user_id` references `Users` table

## `Sources`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| name        | string    | not null              |
| amount      | integer   | not null              |
| frequency   | integer   | not null              |
| created_at  | timestampz| not null              |
| updated_at  | timestampz| not null              |

* `user_id` references `Users` table

## `Expenses`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| name        | string    | not null              |
| amount      | integer   | not null              |
| frequency   | string    | not null              |
| created_at  | timestampz| not null              |
| updated_at  | timestampz| not null              |

* `user_id` references `Users` table

## `Goals`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, foreign key |
| name          | string    | not null              |
| category      | string    | not null              |
| amount        | integer   | not null              |
| end_date      | time      | not null              |
| created_at    | timestampz| not null              |
| updated_at    | timestampz| not null              |

* `user_id` references `Users` table

## `Boards`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| name          | string    | not null                       |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `user_id` references `Users` table

## `BoardImages`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| board_id      | integer   | not null, foreign key          |
| url           | string    | not null         |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `board_id` references `Boards` table

## `Bookmarks`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| article_id    | integer   | not null, foreign key          |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `user_id` references `Users` table
* `article_id` references `Articles` table

## `Articles`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| image_url     | string    | not null                       |
| name          | string    | not null                       |
| text          | string    | not null                       |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |