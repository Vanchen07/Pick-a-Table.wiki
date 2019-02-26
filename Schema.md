# Database Schema
## `Restaurants`
| column Name     | data type | details                  |
|-----------------|-----------|--------------------------|
| `id`              | integer   | not null, primary key |
| `name`            | string    | not null              |
| `price_range`     | integer   | not null              |
| `description`     | text      |                          |
| `address`         | text      | not null              |
| `website`         | string    |                          |
| `phone_number`    | string    | not null              |
| `dining_style`    | string    |                          |
| `dress_code`      | string    |                          |
| `neighborhood_id` | integer   | not null, indexed, foreign key |

* neighborhood_id references neighborhoods
* index on neighborhood_id

## `Neighborhoods`
| column Name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |

## `Cuisines`
| column Name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |

## `RestaurantCuisines`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `restaurant_id` | integer   | not null, indexed, foreign key |
| `cuisine_id`    | integer   | not null, indexed, foreign key |

* restaurant_id references restaurants
* index on restaurant_id
* cuisine_id references cuisines
* index on cuisine_id

## `OperationHours`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `day_of_week`   | integer   |                          |
| `opening_hour`  | time   |                          |
| `closing_hour`  | time   |                          |
| `restaurant_id` | integer   | not null, indexed, foreign key |

* restaurant_id references restaurants
* index on restaurant_id

## `ReservationTimeSlots`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `start_time`    | integer   |                          |
| `end_time`      | integer   |                          |
| `party_size`    | integer   | not null              |
| `user_id`       | integer   | not null, indexed, foreign key  |
| `restaurant_id` | integer   | not null, indexed, foreign key |

* user_id references users
* index on user_id
* restaurant_id references restaurants
* index on restaurant_id

## `Reviews`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `rating`        | integer   |                          |
| `review_body`   | text      |                          |
| `user_id`       | integer   | not null, indexed, foreign key  |
| `restaurant_id` | integer   | not null, indexed, foreign key |

* user_id references users
* index on user_id
* restaurant_id references restaurants
* index on restaurant_id

## `Users`
| column Name     | data type | details                  |
|-----------------|-----------|--------------------------|
| `id`              | integer   | not null, primary key |
| `name`            | string    | not null              |
| `username`        | string    | not null, indexed, unique              |
| `email`           | string    | not null, indexed, unique              |
| `password_digest` | string    | not null               |
| `session_token`   | string    | not null, indexed, unique              |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true