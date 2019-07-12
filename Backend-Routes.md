## `HTML`

* `GET /` `RootController#root` 

***


## API Endpoints

***
### `Users`
* `POST /api/users` - Creates a new user during a signup action
### `Session`
* `DELETE /api/session` - Deletes a logged user's session completing the logout process
* `POST /api/session` - Creates a new session and logs in a user, relevant user information is stored in redux state
### `Posts`
* `GET /api/posts` - Retrieves all posts for the current user
* `POST /api/posts` - Creates a new user post 
* `GET /api/post/:id` - Retrieves a specific user posts by post id
* `DELETE /api/post/:id` - Deletes a specific post by post id