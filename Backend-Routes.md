Backend Routes

***
### HTML

***

- `GET /` StaticPagesController#root

### API Endpoints
***
#### `users`
- `POST /api/users`  -sign up

#### `session`
- `POST  /api/session`  - log in
- `DELETE  /api/session` -log out

### `books`
- `GET /api/books/:id` -returns information about book
- `POST /api/books` -adds new book to the database
- `PATCH /api/books/:id` -updates data from the book 

### `bookshelves`
- `GET /api/users/:user_id/shelves - returns information about a single user bookshelves
- `POST api/shelves` -creates a new bookshelf
- `PATCH /api/shelves/:id` -allows editing the bookshelves (tags only)
- `DELETE /api/shelves` -deletes all bookshelves
- `DELETE /api/shelves/:id` -deletes a single bookshelf

### `reviews`
- `GET /api/reviews/:book_id/`  -returns all reviews for a single book
- `POST /api/reviews/:book_id/` -creates a new review on a book
- `PATCH /api/reviews/:book_id/:id` -edits a review on a book
- `DELETE /api/reviews/:book_id/:id` -deletes a review on a book

### `readstatus`
- `POST /api/readstatus/:book_id/` -adds a book reading status
- `PATCH /api/readstatus/:book_id/` -updates a book reading status



