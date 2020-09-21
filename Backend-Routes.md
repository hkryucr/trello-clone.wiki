# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users` - returns all users
* `GET /api/users/:id/` - returns a user information and its associations 
* `POST /api/users` - signs up
* `PATCH /api/users/:id` - edits a user's information
* `DELETE /api/users/:id` - removes an account

### `session`
* `POST /api/session` - logs in
* `DELETE /api/session` - logs out

### `boards`
* `GET /api/boards` - returns relevant board  
* `GET /api/boards/:id` - returns single board 
* `POST /api/boards` - creates a board -> *** need discussion

## Web Socket
### `EDIT_BOARD`
* `PATCH /api/boards/:id` - edits a board
* `DELETE /api/boards/:id` - removes a board

### `CREATE_COLUMN`
* add a row into `Columns` db
* edit `Boards`

### `UPDATE_TASK`
* edit `Columns` db

### `MOVE_TASK`
* edit `Columns` db

### `MOVE_COLUMN`
* edit 'Columns' db
* 



