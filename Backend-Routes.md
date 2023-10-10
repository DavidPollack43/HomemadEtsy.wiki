# Backend Routes

## HTML
- `GET /`
  - Serves the frontend of your application.

## API Endpoints

### Users
- `POST /api/users`
  - Sign up a new user.

### Session
- `POST /api/session`
  - Log in.
- `DELETE /api/session`
  - Log out.
- `SHOW /api/session`
  - Get current user from frontend and get csrf token and put in session storage

### Products
- `GET /api/products`
  - Returns all products or products filtered by a query. Parameters: search_query which can be a product keyword or seller name.
- `GET /api/products/:id`
  - Returns details of a specific product.
- `POST /api/products`
  - Creates a new product.
- `PATCH /api/products/:id`
  - Edits an existing product.
- `DELETE /api/products/:id`
  - Removes a product.

### Orders
- `GET /api/orders`
  - Returns a list of orders for a user.
- `GET /api/orders/:id`
  - Returns details of a specific order.
- `POST /api/orders`
  - Creates a new order.
- `PATCH /api/orders/:id`
  - Edits an existing order.
- `DELETE /api/orders/:id`
  - Removes an order.
