# Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `Splash`
    * `Login`
    * `Signup`
    * `Board`
    * `Task`
    * `SplashBottom`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/board/`
  * `/task/:id`
