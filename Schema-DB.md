
# **Database Schema**

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_name      | string    | not null, unique          |
| email          | string    | not null, unique          |
| hashedPassword | string    | not null                  |

## `Photos`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| photo_url   | text      | not null                  |
| caption       | string    | not null                  |
* `userId` references `Users` table

## `Comments`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| photo_id    | integer   | not null                  |
| comment     | string    | not null                  |
* `userId` references `Users` table

