# HTML 
* `GET /` - `StaticPagesController#root`

# API Endpoints

## `Users`
* `POST /api/users` - sign up a user
* `GET /api/users` - return all users 

## `Session`
* `GET /api/session` - retrieve current user
* `POST /api/session` - login a user
* `DELETE /api/session` - logout a user

## `Songs` 
* `GET /api/songs` - return all songs 

## `Playlists` 
Playlists
* `GET /api/playlists/` - return all playlists
* `GET /api/playlists/:playlist_id` - returns playlist's show page
* `POST /api/playlists` - create a new playlist
* `PATCH /api/playlists/:playlist_id` - update a playlist
* `DELETE /api/playlists/:playlist_id` - delete a playlist

