## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users` 
* `POST /api/users/` - user sign-up post request
* `GET /api/users/:id` - get user info

### `session(login)`
* `POST /api/session/` log in 
* `DELETE api/session/` log out 

### `tags`
* `POST /api/tags` add a new tag to db
* `GET /api/tags/:id` get a tag from the db

### `labels`
* `POST /api/labels/` add a new label to db
* `GET /api/labels/:id` returns a label from the db
* `DELETE /api/labels/:id` deletes a label from db

### `artists`
* `POST api/artists/` add a new artist to db
*  `PATCH api/artists/:id/edit` edit an artist
* `GET api/artists/:id` return an artist from db 
* `DELETE api/artists/:id` delete an artist from db 

### `albums`
* `POST api/artists/:id/albums/` add an album to an artists discography 
* `PATCH api/artists/:id/albums/:id` edit an album
* `GET api/artists/:id/albums` return an artists albums   
* `GET api/artists/:id/albums/:id` return an album
* `DELETE api/artists/:id/albums/:id` delete an album

### `tracks`
* `POST /api/artists/:id/albums/:id/tracks` add a track to the db
* `DELETE /api/artists/:id/albums/:id/tracks/:id` delete a track from the db 

