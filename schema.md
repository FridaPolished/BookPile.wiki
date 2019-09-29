
***

Database Schema

***

## users
| column name      | data type   | details                    |
| :--------------- |:-----------:| :--------------------------|
| id               | integer     | not null, primary key      |
| username         | string      | not null, indexed, unique  |
| email            | string      | not null, indexed, unique  |
| password_digest  | string      | not null                   |
| session_token    | string      | not null, indexed, unique  |
|created_at        | datetime    | not null                   |
| updated_at       | datetime    | not null                   |


***


## books
| column name      | data type    | details                    |
| :--------------- |:-----------: | :--------------------------|
| id               | integer      | not null, primary key      |
| title            | string       | not null, indexed          |
| author           | string       | not null, indexed          |
| description      | text         | not null                   |
| review_id        | integer      | foreign_key                |
| created_at       | datetime     | not null                   |
| updated_at       | datetime     | not null                   |


***


## bookshelves
| column name      | data type   | details                    |
| :--------------- |:-----------:| :--------------------------|
| id               | integer     | not null, primary key      |
| name             | string      | not null, indexed          |
| user_id          | integer     | foreign key                |
|created_at        | datetime    | not null                   |
| updated_at       | datetime    | not null                   |