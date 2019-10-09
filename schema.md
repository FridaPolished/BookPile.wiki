
***

# Database Schema

***

## `users`
| column name      | data type   | details                    |
| :--------------- |:-----------:| :--------------------------|
| id               | integer     | not null, primary key      |
| name             | string      | not null                   |
| email            | string      | not null, indexed, unique  |
| password_digest  | string      | not null                   |
| session_token    | string      | not null, indexed, unique  |
|created_at        | datetime    | not null                   |
| updated_at       | datetime    | not null                   |
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

***


## `books`
| column name      | data type    | details                    |
| :--------------- |:-----------: | :--------------------------|
| id               | integer      | not null, primary key      |
| title            | string       | not null, indexed          |
| author           | string       | not null, indexed          |
| year             | string       |                            |
| description      | text         |                            |
| image_url        | string       |                            |
| user_id          | integer      | foreign_key, not null      |
| bookshelf_id     | integer      | foreign_key                |
| created_at       | datetime     | not null                   |
| updated_at       | datetime     | not null                   |

* `user_id` references `users`
* index on `title`
* index on `author`
* `bookshelf_id` references `bookshelves`

***


## `bookshelves`
| column name      | data type   | details                    |
| :--------------- |:-----------:| :--------------------------|
| id               | integer     | not null, primary key      |
| name             | string      | not null, indexed          |
| user_id          | integer     | foreign key, indexed       |
| created_at       | datetime    | not null                   |
| updated_at       | datetime    | not null                   |

* `user_id` references `users`
* index on `name`


## `reviews`
| column name      | data type      | details                              |
| :--------------- |:--------------:| :------------------------------------|
| id               | integer        | not null, primary key                |
| user_id          | integer        | not null, foreign key                |
| book_id          | integer        | not null, foreign key, indexed       |
| body             | varchar(15000) | not null                             |
| rating           | integer        |                                      |
* `user_id` references `users`
* `book_id` references `books`
* index on `book_id`


## `readstatus`
| column name      | data type      | details                              |
| :--------------- |:--------------:| :------------------------------------|
| id               | integer        | not null, primary key                |
| user_id          |integer         | not null, foreign key                |
| book_id          | integer        | not null, foreign key, indexed       |
| reading_status   | string         |                                      |

* `user_id` references `users`
* `book_id` references `books`
* index on `book_id`

## `shelves`
| column name      | data type      | details                         |
| :--------------- |:--------------:| :-------------------------------|
| id               | integer        | not null, primary key           |
| book_id          | integer        | foreign key, not null, indexed  |
| bookshelf_id     | integer        | foreign key, not null, indexed  |

* `book_id` references `books`
* `bookshelf_id` references `bookshelves`