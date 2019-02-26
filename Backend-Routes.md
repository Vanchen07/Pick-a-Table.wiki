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
### `reservationTimeSlots`
* `GET /api/reservationTimeSlots` - returns reservation time slots
* `POST /api/reservationTimeSlots` - create a reservation time slot
* `GET /api/reservationTimeSlots/:id` - returns a reservation time slot
* `PATCH /api/reservationTimeSlots/:id` - edit a reservation time slot
### `reviews`
* `GET /api/reviews` - returns reviews
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review
