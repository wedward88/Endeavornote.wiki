# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `notebooks`
+ `GET /api/notebooks` - returns relevant notebooks
+ `GET /api/notebooks/:id` - returns a single notebook
+ `POST /api/notebooks` - creates a notebook
+ `PATCH /api/notebooks/:id` - edit a notebook (name only)
+ `DELETE /api/notebooks/:id` - deletes a notebook

### `notes`
+ `GET /api/notebooks/:notebook_id/notes` - returns all notes
+ `GET /api/notebooks/:notebook_id/notes/:id` - returns a single note
+ `POST /api/notebooks/:notebook_id/notes` - create a note
+ `PATCH /api/notebooks/:notebook_id/notes/:id` - edit a note
+ `DELETE /api/notebooks/:notebook_id/notes` - delete a note

### `tags`
+ `GET /api/tags - returns all tags
+ `GET /api/tags/:id - returns a single tag
+ `POST /api/tags - creates new tag
+ `PATCH /api/tags/:id - edit a tag
+ `DELETE /api/tags/:id - delete a tag