# Database Schema
## `restaurants`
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
| `cuisine_id` | integer   | not null, indexed, foreign key |

* `neighborhood_id` references neighborhoods
* index on `neighborhood_id`
* `cuisine_id` references cuisines
* index on `cuisine_id`

## `neighborhoods`
| column Name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |

## `cuisines`
| column Name | data type | details                  |
|-------------|-----------|--------------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |

## `operation_hours`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `day_of_week`   | integer   |                          |
| `opening_hour`  | time   |                          |
| `closing_hour`  | time   |                          |
| `restaurant_id` | integer   | not null, indexed, foreign key |

* `restaurant_id` references restaurants
* index on `restaurant_id`

## `reservations`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `party_size`    | integer   | not null              |
| `user_id`       | integer   | not null, indexed, foreign key  |
| `restaurant_id` | integer   | not null, indexed, foreign key |
| `time_slot_id`      | time   | not null, indexed, foreign key                         |

* `user_id` references users
* index on `user_id`
* `restaurant_id` references restaurants
* index on `restaurant_id`
* `time_slot_id` references time_slots
* index on `time_slot_id`

## `time_slots`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `start_time`    | time   |                          |

## `reviews`
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | not null, primary key |
| `rating`        | integer   |                          |
| `review_body`   | text      |                          |
| `user_id`       | integer   | not null, indexed, foreign key  |
| `restaurant_id` | integer   | not null, indexed, foreign key |

* `user_id` references users
* index on `user_id`
* `restaurant_id` references restaurants
* index on `restaurant_id`

## `users`
| column Name     | data type | details                  |
|-----------------|-----------|--------------------------|
| `id`              | integer   | not null, primary key |
| `name`            | string    | not null              |
| `username`        | string    | not null, indexed, unique              |
| `email`           | string    | not null, indexed, unique              |
| `password_digest` | string    | not null               |
| `session_token`   | string    | not null, indexed, unique              |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true