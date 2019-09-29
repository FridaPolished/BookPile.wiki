
***

###### Database Schema

***

#### `users`
| column name      | data type   | details                    |
| :--------------- |:-----------:| :--------------------------|
| id               | integer     | not null, primary key      |
| username         | string      | not null, indexed, unique  |
| email            | string      | not null, indexed, unique  |
| password_digest  | string      | not null                   |
| session_token    | string      | not null, indexed, unique  |
|created_at        | datetime    | not null                   |
| updated_at       | datetime    | not null                   |
* index on `username`, `unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

***


#### `books`
| column name      | data type    | details                    |
| :--------------- |:-----------: | :--------------------------|
| id               | integer      | not null, primary key      |
| title            | string       | not null, indexed          |
| author           | string       | not null, indexed          |
| description      | text         | not null                   |
| user_id          | integer      | foreign_key                |
| created_at       | datetime     | not null                   |
| updated_at       | datetime     | not null                   |

* `user_id` references `users`
* index on `title`
* index on `author`

***


#### `bookshelves`
| column name      | data type   | details                    |
| :--------------- |:-----------:| :--------------------------|
| id               | integer     | not null, primary key      |
| name             | string      | not null, indexed          |
| user_id          | integer     | foreign key, indexed       |
|created_at        | datetime    | not null                   |
| updated_at       | datetime    | not null                   |

* `user_id` references `users`
* index on `name`