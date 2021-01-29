## `users`

|   Column Name   | Data Type | Details                                                            |
|-----------------|-----------|--------------------------------------------------------------------|
| `id`         | int       | Not null. Index, primary key                                       |
| `username`           | string    | Not null, index, unique, validate email type with helper method    |
| `password_digest` | string    | Not null                                                           |
| `session_token`   | string    | Not null, index, unique                                            |
| `location`    | string    | index              |
| `country`     | string    | Not null                     |
| `created_at`      | timestamp |                                                                    |
| `updated_at`      | timestamp |                                                                    |

Associations 
* A user has one `bread_profile`
* A user optionally has many reviews


## `breads`

| Column Name | Data Type | Details                      |
|-------------|-----------|------------------------------|
| `id`      | int       | Not null, index, primary key |
| `name`     | string    | Not null              |
| `country_of_origin` | string    | limit 500                    |
| `price`     | float       | Not null |
| `description`     | text       | Not null |
| `review_id`     | int       | `allow_nil` |
| `created_at`  | timestamp |                              |
| `updated_at`  | timestamp |                              |

Associations
* A bread optionally has many reviews


## `bread_profile`

| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| `id`    | int       | Not null, index, primary key  |
| `user_id`    | int       | Not null, foreign key, index |
| `bread_density`  | string    | Not null               |
| `flour_type` | string    | Not null                   |
| `flavor_profile` | string    | limit 500                    |
| `filling` | string    | `allow_nil`                   |
| `crust` | int   | limit 500                    |
| `created_at`  | timestamp |                               |
| `updated_at`  | timestamp |                               |

Note
* To be used for user's bread profile

Associations
* A `bread_profile` belongs to a user



## `reviews`

| Column Name | Data Type | Details         |
|-------------|-----------|-----------------|
| `id`          | int       | Not null, index, primary key |
| `user_id`          | int       | Not null, index |
| `body`          | text       | Not null   |
| `rating`      | int       | Not null, index |
| `bread_id`    | int       | Not null, index, foreign_key |
| `created_at`  | timestamp |                 |
| `updated_at`  | timestamp |                 |

Associations
* A review belongs to a `user_id`



## Joins Table `cart_items`

| Column Name     | Data Type | Details                      |
|-----------------|-----------|------------------------------|
| `id` | int       | Not null, index, primary key |
| `user_id`         | int       | Not null, index, foreign key |
| `bread_id`     | int       | Not null, index, foreign key |
| `qty`     | int       | Not null, index, foreign key |
| `created_at`      | timestamp |                              |
| `updated_at`      | timestamp |                              |

Associations
* joins items and user for the cart

