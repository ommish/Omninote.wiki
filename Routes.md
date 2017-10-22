logged# Routes

## HTML
+ `GET / StaticPagesController#root` if logged in, shows notes index page; otherwise shows default page

## API Endpoints

### `users`
+ `POST /api/users` sign up

### `session`
+ `POST /api/session` log in
+ `DELETE /api/session` log out

### `Notebooks`
+ `GET /api/notebooks` returns all notebooks belonging to current user
+ `GET /api/notebooks/:id` returns specified notebook and associated notes
+ `POST /api/notebooks` creates new notebook
+ `PATCH /api/notebooks/:id` edits existing notebook
+ `DELETE /api/notebooks/:id` deletes existing notebook

### `Notes`
+ `GET /api/notes` returns all notes belonging to current user
+ `GET /api/notes/:id` returns specified note
+ `POST /api/notes` creates new note
+ `PATCH /api/notes/:id` edits existing note
+ `DELETE /api/notes/:id` deletes existing note

### `Tags`
+ `GET /api/tags` returns all tags belonging to current user
+ `GET /api/tags/:id` returns specified tag and associated notes
+ `POST /api/tags` creates new tag
+ `PATCH /api/tags/:id` edits existing tag
+ `DELETE /api/tags/:id` edits existing tag

### `Taggings`
+ `POST /api/taggings` creates new tagging
+ `DELETE /api/taggings` deletes existing tagging

## Frontend Routes
+ `/` default page only renders if not logged in
+ `/login` redirects to `/notes` after login
+ `/signup` redirects to `/notes` after signup
+ `/notes` redirects to `/notes/:id` of most recent note if any notes exist
+ `/notes/:id`
+ `/notebooks/:id` redirects to `/notebooks/:notebookId/:noteId` of most recent note in notebook if any notes exist
+ `/notebooks/:notebookId/:noteId`
+ `/taggednotes/:tagId` indexes notes tagged with :tagId, redirects to `/taggednotes/:tagId/:noteId` of most recent note among notes with same tag
+ `/taggednotes/:tagId/:noteId` indexes notes tagged with :tagId
