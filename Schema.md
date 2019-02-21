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

# Neighborhood
| column Name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | null: false, primary key |
| name        | string    | null: false              |