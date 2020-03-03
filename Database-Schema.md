`users`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `firstName`       | string    | not null              |
| `lastName`        | string    | not null              |
| `email`           | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | string    | not null              |

-index on email, unique: true
-index on session_token, unique: true


`products`

| column_name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | primary_key, not null |
| `category_id` | integer   | foreign_key, not null |
| `type`        | string    | not null              |
| `name`        | string    | not null              |
| `description` | string    | not null              |
| `size`        | string    | not null              |
| `details`     | string    | not null              | 
| `price`       | integer   | not null              |


change to category
-index on id, unique: true
-index on category_id



`shopping_cart`

| column_name   | data type | details     |
|---------------|-----------|-------------|
| `id`          | integer   | primary_key |
| `product_id`  | integer   | foreign_key |
| `user_id`     | integer   | foreign_key |
| `quantity`    | integer   | not null.   |

-index on user_id, unique: true
-index on product_id, 


`reviews`

| column_name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | primary key, not null |
| `user_id`     | integer   | foreign key, not null |
| `product_id`  | integer   | foreign key, not null |
| `body`        | string    | not null              |
| `rating`      | integer   | not null              |

-index on user_id, 
-index on product_id,


