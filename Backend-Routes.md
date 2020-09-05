# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
###  `users`
* `POST /api/users` - sign up
###  `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
###  `restaurants`
* `GET /api/restaurants` - returns index of restaurants
* `GET /api/restaurants/:id` - returns a restaurant
### `reservations`
* `GET /api/reservations` - returns all reservations for user
* `POST /api/reservations` - create a reservation
* `GET /api/reservations/:id` - returns a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - remove a reservation
### `reviews`
* `GET /api/reviews` - returns all reviews for user
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review
