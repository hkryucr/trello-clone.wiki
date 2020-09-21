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

### `columns`
* `GET /api/columns` - returns relevant column  
* `GET /api/columns/:id` - returns single column 
* `POST /api/columns` - creates a column -> *** need discussion
* `PATCH /api/columns/:id` - edits a column
* `DELETE /api/columns/:id` - removes a column


### `tasks`
* `GET /api/tasks` - returns relevant tasks
* `GET /api/tasks/:id` - returns single task 
* `POST /api/tasks` - creates a column -> *** need discussion
* `PATCH /api/tasks/:id` - edits a task
* `DELETE /api/tasks/:id` - removes a task



