Components are organized as follows: 
* `Root`
  * `App`
    * `Header`
    * (main component goes here)
    * `Footer`

The following routes will render their components:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/register`
  * `SessionForm`
* `/categories`
  * `CategoryIndex`
  * `CategoryIndexItem`
* `/categories/:id/products`
  * `CategoryProductIndex`
  * `CategoryProductIndexItem`
* `/categories/:id/products/:id`
  * `ProductShow`
* `/cart/:id`
  * `CartShow`
  * `CartItem`