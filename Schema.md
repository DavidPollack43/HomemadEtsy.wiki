# Postgres Database Schema

## **`Users`**
| column name     | data type | details                                 |
|-----------------|-----------|-----------------------------------------|
| `id`              | bigint    | not null, primary key                   |
| `username`        | string    | not null, indexed, unique               |
| `email`           | string    | not null, indexed, unique               |
| `password_digest` | string    | not null                                |
| `session_token`   | string    | not null, indexed, unique               |
| `created_at`      | datetime  | not null                                |
| `updated_at`      | datetime  | not null                                |

- index on username, unique: true
- index on email, unique: true
- index on session_token, unique: true
- has_many :products
- has_many :carts
- has_many :orders

## **`products`**
| column name     | data type | details                                 |
|-----------------|-----------|-----------------------------------------|
| `id`              | bigint    | not null, primary key                   |
| `seller_id`       | bigint    | not null, indexed, foreign key          |
| `title`           | string    | not null                                |
| `description`     | text      |                                         |
| `price`           | decimal   | not null                                |
| `stock_quantity`  | integer   |                                         |
| `category_id`     | bigint    | not null, indexed, foreign key          |
| `created_at`      | datetime  | not null                                |
| `updated_at`      | datetime  | not null                                |

- seller_id references users
- catergory_id references categories
- index on seller_id
- belongs_to :seller
- belongs_to :category
- has_many :cart_items
- has_many :order_items

## **`categories`**
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `name`        | string    | not null, unique      |

- has_many :product_categories

## **`carts`**
| column name | data type | details                          |
|-------------|-----------|----------------------------------|
| `id`          | bigint    | not null, primary key            |
| `user_id`     | bigint    | not null, indexed, foreign key   |
| `created_at`  | datetime  | not null                         |
| `updated_at`  | datetime  | not null                         |

- user_id references users
- index on user_id, unique: true
- belongs_to :user
- has_many :cart_items

## **`cart_items`**
| column name | data type | details                          |
|-------------|-----------|----------------------------------|
| `id`          | bigint    | not null, primary key            |
| `cart_id`     | bigint    | not null, indexed, foreign key   |
| `product_id`  | bigint    | not null, indexed, foreign key   |
| `quantity`    | integer   | not null                         |
| `created_at`  | datetime  | not null                         |
| `updated_at`  | datetime  | not null                         |

- cart_id references carts
- product_id references products
- index on cart_id
- index on product_id
- belongs_to :cart
- belongs_to :product

## **`orders`**
| column name | data type | details                          |
|-------------|-----------|----------------------------------|
| `id`          | bigint    | not null, primary key            |
| `buyer_id`    | bigint    | not null, indexed, foreign key   |
| `total_price` | decimal   |                                  |
| `status`      | string    |                                  |
| `created_at`  | datetime  | not null                         |
| `updated_at`  | datetime  | not null                         |

- buyer_id references users
- index on buyer_id
- belongs_to :buyer
- has_many :order_items

## **`order_items`**
| column name               | data type | details                          |
|---------------------------|-----------|----------------------------------|
| `id`                        | bigint    | not null, primary key            |
| `order_id`                  | bigint    | not null, indexed, foreign key   |
| `product_id`                | bigint    | not null, indexed, foreign key   |
| `quantity`                  | integer   | not null                         |
| `price_at_time_of_purchase` | decimal   | not null                         |
| `created_at`                | datetime  | not null                         |
| `updated_at`                | datetime  | not null                         |

- order_id references orders
- product_id references products
- index on order_id
- index on product_id
- belongs_to :order
- belongs_to :product
