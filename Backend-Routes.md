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
* A signed in user will be able to get a specific photo

### `POST /photos`
* A signed in user will be able to create a new post with a photo.

### `PUT /photos/:id`
* A signed in user will be able to edit their photo's caption.

### `DELETE /photos/:id`
* A signed in user will be able to delete their own photo from their photo feed.

# `/comments`
### `GET /comments/:id`
* A signed in user will be able to see all of the comments for a specific photo.

### `POST /comments`
* A signed in user will be able to create a create a comment on any photo.

### `PUT /comments/:id`
* A signed in user will be able to edit their comment and have it update in real time on the website.

### `DELETE /comments/:id`
* A signed in user will be able to delete their comment if they need to.


