Restaurant
| column            | datatype | validation  |
|-------------------|----------|-------------|
| id                | integer  | null: false |
| name              | string   | null: false |
| price_range       | integer  | null: false |
| description       | text     |             |
| address           | text     | null: false |
| website           | string   |             |
| phone_number      | string   | null: false |
| dining_style      | string   |             |
| dress_code        | string   |             |
| neighborhood_id   | string   | null: false |

Neighborhood
|      |         |             |
|------|---------|-------------|
| id   | integer | null: false |
| name | string  | null: false |

Cuisine
|      |         |             |
|------|---------|-------------|
| id   | integer | null: false |
| name | string  | null: false |

RestaurantCuisine
|               |         |             |
|---------------|---------|-------------|
| id            | integer | null: false |
| restaurant_id | integer | null: false |
| cuisine_id    | integer | null: false |

OperationHour
|               |         |             |
|---------------|---------|-------------|
| id            | integer | null: false |
| day_of_week   | integer |             |
| opening_hour  | integer |             |
| closing_hour  | integer |             |
| restaurant_id | integer | null: false |

ReservationTimeSlot
|               |         |             |
|---------------|---------|-------------|
| id            | integer | null: false |
| start_time    | integer |             |
| end_time      | integer |             |
| user_id       | integer | null: false |
| restaurant_id | integer | null: false |
| party_size    | integer | null: false |

Review
|               |         |             |
|---------------|---------|-------------|
| id            | integer | null: false |
| rating        | integer |             |
| review_body   | text    |             |
| user_id       | integer | null: false |
| restaurant_id | integer | null: false |

User 
|                 |         |             |
|-----------------|---------|-------------|
| id              | integer | null: false |
| name            | string  | null: false |
| email           | string  | null: false |
| password_digest | string  | null: false |