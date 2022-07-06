Backend API routes
# `/users`
### `GET /users/:id`
* A signed in user will only be able to see their own profile and information.

### `PUT /users/:id`
* A signed in user will be able to update their information.

### `POST /users/login`
* Users can login.

### `POST /users/register`
* Users can register new a new account.

# `/photos`
### `GET /photos/:id`
* A signed in user will be able to have multiple watchlists with multiple stocks inside each watchlist

### `POST /photos`
* A signed in user will be able to create a new watchlist to compartmentalize different stock sectors.

### `PUT /photos/:id`
* A signed in user will be able to edit their watchlist and remove the associated stocks that are under the specified watchlist.

### `DELETE /photos/:id`
* A signed in user will be able to delete an entire watchlist and all of its associated stocks within that watchlist.

# `/comments`
### `GET /comments/:id`
* A signed in user will be able to have multiple watchlists with multiple stocks inside each watchlist

### `POST /comments`
* A signed in user will be able to create a new watchlist to compartmentalize different stock sectors.

### `PUT /comments/:id`
* A signed in user will be able to edit their watchlist and remove the associated stocks that are under the specified watchlist.

### `DELETE /comments/:id`
* A signed in user will be able to delete an entire watchlist and all of its associated stocks within that watchlist.


