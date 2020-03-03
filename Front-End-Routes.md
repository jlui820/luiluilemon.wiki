Our components are organized as follows:
* `Root`
  * `App`
     * `NavBar`
     * `Main`
     * `Footer`
The following routes, defined in App, will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/products`
  *  `ProductsIndex`
* `/products/:id`
  *  `ProductsShow`
      * `type`
      * `name`
      * `description`
      * `size`
      * `details`
      * `price`
* `/cart/`
  * `users cart`
