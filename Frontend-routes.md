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

* `/books/:bookId`
   * Book
      *ReviewsIndex
      *ReviewsForm

* `/books/:bookId/edit` (optional, not a main feature in the original site)
   * BookForm
* `/books/new` (optional, not a main feature in the original site)
    * BookForm

* `/users/:userId/shelves`
   * BookshelfIndex
* `/shelves/new`
   * BookshelfForm
* `/shelves/:shelfId/edit`
   * BookshelfForm
* `/shelves/:shelfId/:bookId`
   * BookshelfItem















