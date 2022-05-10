# **Database Schema**

![Screen Shot 2022-05-09 at 23 28 09](https://user-images.githubusercontent.com/18482572/167562475-108e0013-a853-4150-ba24-adb09afd5267.png)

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

## `Likes`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| liked       | boolean   | not null                  |
* `userId` references `Users` table
