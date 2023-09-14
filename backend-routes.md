# Backend Routes
## HTML

## API Endpoints
### `users`
* `GET /api/users`-returns the user information
* `POST /api/users`-sign up
* `GET /api/users/:userId`-returns a user page displaying reservation information
### `session`
* `GET /api/session`-restore session
* `POST /api/session`-log in
* `DELETE /api/session`-log out
### `restaurants`
* `GET /api/restaurants`-returns relevant restaurants(filtered by `data`/`params`)
* `GET /api/restaurants/:id`-returns restaurant
### `reservations`
* `GET /api/reservations/new`-returns a reservation form (not sure if I need this?)
* `POST /api/reservations`-creates a reservation
* `GET /api/reservations/:id`-returns reservation information
* `GET /api/reservations/:id/edit`-returns update reservation form
* `PATCH /api/reservations/:id`-modifies reservation information
* `DELETE /api/reservations/:id`-deletes a reservation
### `reviews`
* `GET /api/reviews`-returns relevant reviews(filtered by `data`/`params`)
* `GET /api/reviews/new`-returns a review form (not sure if I need this?)
* `POST /api/reviews`-creates a review
