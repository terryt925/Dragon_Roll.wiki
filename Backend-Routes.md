## `Users`
+ `POST /api/users` - sign up

## `Session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

## `Show`
+ `GET /api/shows` - returns all of the shows (index)
+ `GET /api/shows/:show_id` - returns the selected show (show)

## `Genres`
+ `GET /api/genres` - return all of the genres (index)

## `Lists`
+ `GET /api/lists` - returns all of the list items (index)
+ `POST /api/lists` - adds selected item onto list (create)
+ `DELETE /api/lists/:list_id` - removes the selected list item from list (destroy)
+ `PATCH /api/lists/:list_id` - users are able to reorder a list item on the list (update)

## `Show_Genres`
+ `GET /api/show_genres/:genre_id` - fetches data for shows relating to the specific genre selected

