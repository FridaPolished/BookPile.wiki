Frontend Routes

***


Components are organized in this manner:

* `Root`
   * `App`
     * `NavBar`
     - Main component
     * `Footer`


***
The following routes are defined in `App`, these will render between `NavBar` and `Footer` :

*   `/`
   * Splash

* `/`
   * Session forms (both are displayed in the same page)

* `/book/show/:bookId`
   * Book
* `/book/edit/:bookId`
   * BookForm
* `/book/new` 
    * BookForm

* `/books/review/list/:user_id`
   * BookshelfIndex
* `/books/shelf/edit`
   * BookshelfForm
* `/books/shelf/new`
   * BookshelfForm
* `/books/review/list/:book_id`
   * BookshelfItem















