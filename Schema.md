# Restaurant
| column Name     | data type | details                  |
|-----------------|-----------|--------------------------|
| id              | integer   | null: false, primary key |
| name            | string    | null: false              |
| price_range     | integer   | null: false              |
| description     | text      |                          |
| address         | text      | null: false              |
| website         | string    |                          |
| phone_number    | string    | null: false              |
| dining_style    | string    |                          |
| dress_code      | string    |                          |
| neighborhood_id | string    | null: false, foreign key |

* neighborhood_id references neighborhoods
* index on neighborhood_id

# Neighborhood
| column Name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | null: false, primary key |
| name        | string    | null: false              |

# Cuisine
| column Name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | null: false, primary key |
| name        | string    | null: false              |

# RestaurantCuisine
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| id            | integer   | null: false, primary key |
| restaurant_id | integer   | null: false, foreign key |
| cuisine_id    | integer   | null: false, foreign key |

* restaurant_id references restaurants
* index on restaurant_id
* cuisine_id references cuisines
* index on cuisine_id

# OperationHour
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| id            | integer   | null: false, primary key |
| day_of_week   | integer   |                          |
| opening_hour  | integer   |                          |
| closing_hour  | integer   |                          |
| restaurant_id | integer   | null: false, foreign key |

* restaurant_id references restaurants
* index on restaurant_id

# ReservationTimeSlot
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| id            | integer   | null: false, primary key |
| start_time    | integer   |                          |
| end_time      | integer   |                          |
| party_size    | integer   | null: false              |
| user_id       | integer   | null:false, foreign key  |
| restaurant_id | integer   | null: false, foreign key |

* user_id references users
* index on user_id

# Review
| column Name   | data type | details                  |
|---------------|-----------|--------------------------|
| id            | integer   | null: false, primary key |
| rating        | integer   |                          |
| review_body   | text      |                          |
| user_id       | integer   | null:false, foreign key  |
| restaurant_id | integer   | null: false, foreign key |

* user_id references users
* index on user_id
* restaurant_id references restaurants
* index on restaurant_id

# User
| column Name     | data type | details                  |
|-----------------|-----------|--------------------------|
| id              | integer   | null: false, primary key |
| name            | string    | null: false              |
| email           | string    | null: false              |
| password_digest | string    | null:false               |
| session_token   | string    | null: false              |

* index on username, unique: true
* index on session_token, unique: true