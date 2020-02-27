Components are organized as follows: 
* Root
  * App
    * NavBar
    * (main component goes here)
    * Footer

The following routes will render their components:

* /
  * Splash
* /login
  * SessionForm
* /register
  * SessionForm
* /categories
  * CategoryIndex
  * CategoryIndexItem
* /categories/:id
  * CategoryProductIndex
  * CategoryProductIndexItem
* /categories/:id/product/:id
  * ProductShow
* /cart/:id
  * CartShow
  * CartItem