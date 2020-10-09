# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:userId` -- user's show page
* `POST /api/users` -- signs up a new user
### `sessions`
* `POST /api/session - log in`
* `DELETE /api/session - log out`
### `books` 
* `GET /api/books` -- retrieves books from book list
* `GET /api/books/:book_id` -- retrieves a single book
### `reviews`
* `POST /api/books/:book_id/review` -- creates a new review for a particular book 
* `UPDATE /api/books/:book_id/review` --  publisher of review can update the review
* `DELETE /api/books/:book_id/review` -- publisher of the review can delete the review