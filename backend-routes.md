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
* `GET /api/books/:bookID` -- retrieves a single book
### `reviews`
* `GET /api/books/:bookID/reviews` -- retrieves reviews for a single book
* `POST /api/books/:bookID/review` -- creates a new review for a particular book 