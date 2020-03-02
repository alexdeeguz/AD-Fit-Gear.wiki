## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `Users`
* `POST /api/users` - sign up
### `Session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out
### `Categories`
* `GET /api/categories` - returns product categories
### `Products`
* `GET /api/categories/:categoryId/products` - returns products for a specific category
* `GET /api/categories/:categoryId/products/:productId` - returns a specific product
### `Cart Items`
* `GET /api/cartItems` - returns items in shopping cart
* `POST /api/cartItems` - add item to shopping cart
* `PATCH /api/cart_items/:id` - edit item/quantity in shopping cart
* `DELETE /api/cart_items/:id` - remove item from shopping cart

