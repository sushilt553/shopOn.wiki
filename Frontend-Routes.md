Our components are organized as follows:

* `Root`
  * `App`
    * `Navbar`
    * switch component goes over here

The following routes, defined in `App`, will render components below `Navbar`.

* `/`
  * `SplashPage`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/profile`
  * `ProfilePage`

* `/products`
  * `ProductIndex`
    * `ProductIndexItem`

* `/products/new`
  * `ProductCreateForm`

* `/products/:id`
  * `ProductShow`

* `/products/:id/edit`
  * `ProductsEditForm`

* `/categories`
  * `CategoryIndex`

* `/categories/:category`
  * `CategoryShow`

* `/search/:name`
  * `SearchIndex`

* `/cart`
  * `CartShow`


