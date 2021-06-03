## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users` 
* `POST /api/users/` - user sign-up post request
* `GET /api/users/:id` - get user info

### `session(login)`
* `POST /api/session/` log in 
* `DELETE api/session/` log out 

### `artists`
* `GET api/artists/:id` return an artist from db 

### `albums`
* `GET api/artists/:id/albums` return an artists albums   
* `GET api/artists/:id/albums/:id` return an album

### `carts`
* `GET` api/carts/:id return a users cart 
* `POST` api/carts/:id create a users cart
* `PATCH` api/carts/:id edit a users cart
* `DELETE` api/carts/:id delete a users cart



