# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints
###  `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
###  `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
###  `restaurants`
* `GET /api/restaurants` - returns restaurants
* `GET /api/restaurants/:id` - returns a restaurant
###  `neighborhoods`
* `GET /api/neighborhoods` - returns neighborhoods
### `cuisines`
* `GET /api/cuisines` - returns cuisines
### `reservations`
* `GET /api/reservations` - returns reservations
* `POST /api/reservations` - create a reservation
* `GET /api/reservations/:id` - returns a reservation
* `PATCH /api/reservations/:id` - edit a reservation
* `DELETE /api/reservations/:id` - remove a reservation
### `time_slots`
* `GET /api/time_slots` - returns time slots
### `reviews`
* `GET /api/reviews` - returns reviews
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review
