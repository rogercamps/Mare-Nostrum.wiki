# **Database Schema**

![Screen Shot 2022-05-10 at 11 06 32](https://user-images.githubusercontent.com/18482572/167693941-b2b54f82-db05-4438-93b5-cdbb67094a14.png)

## `Users`
***
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_name      | string    | not null, unique          |
| hashedPassword | string    | not null                  |

## `Posts`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| photo_url   | text      | not null                  |
| caption     | string    | not null                  |
| created_at  | timestamp | not null                  |
* `userId` references `Users` table

## `Comments`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| post_id     | integer   | not null                  |
| comment     | string    | not null                  |
| created_at  | timestamp | not null                  |
* `userId` references `Users` table

## `Likes`
***
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, foreign key     |
| liked       | boolean   | not null                  |
* `userId` references `Users` table
