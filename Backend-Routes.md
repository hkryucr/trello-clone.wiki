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
* edits `name` in `Boards`
* removes `name` in `Boards`

### `CREATE_COLUMN`
* add a new column into `Columns`
* edit column attr in `Boards` - push a new column id

### `UPDATE_TASK`
* edit `Tasks`

### `MOVE_TASK`
* edit `Columns` - reorder tasks array

### `MOVE_COLUMN`
* edit `Boards` - reorder columns array




