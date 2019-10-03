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
- `GET /api/book/:id` -returns information about book
- `POST /api/book/new` -adds new book to the database
- `PATCH /api/book/edit/:id` -updates data from the book 

### `bookshelves`
- `GET /api/review/list/:user_id`  -returns information about bookshelves
- `POST api/shelf` -creates a new bookshelf
- `PATCH /api/shelf/edit` -allows editing the bookshelves (tags only)
- `DELETE /api/shelf` -deletes all bookshelves
- `DELETE /api/shelf/:id` -deletes a single bookshelf

### 





