
# [DB Schema Link](https://dbdiagram.io/d/66c6509aa346f9518cb88cba)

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
* `Users` has many `Bookmarks` associations

## `Budgets`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| start_date  | date      | not null              |
| end_date    | date      | not null              |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |

* `user_id` references `Users` table

## `Budget Items`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| budget_id   | integer   | not null, foreign key |
| item_type   | date      | not null              |
| item_id     | date      | not null              |

* `budget_id` references `Budgets` table

## `Income Sources`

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
| end_date      | date      | not null              |
| created_at    | timestampz| not null              |
| updated_at    | timestampz| not null              |

* `user_id` references `Users` table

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
| title         | string    | not null                       |
| url           | string    | not null                       |
| text          | text      | not null                       |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

*`Articles` has a one-to-one Association with `Bookmarks`

## `Reminders`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| title         | string    | not null                       |
| description   | text      | not null                       |
| date          | date      | not null                       |
| created_at    | timestampz| not null                       |
| updated_at    | timestampz| not null                       |

* `user_id` references `Users` table