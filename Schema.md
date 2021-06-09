# ## ### Documentation
## Schema

### `Users` 
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `username` | string | not null, unique | yes |
| `email` | string | not null, unique | yes |
| `password_digest` | string | not null | no |
| `session_token` | string | not null, unique | yes |
| `album_id` | integer | not null, foreign key for albums purchased by a user, unique | yes |
| `created_at` | timestamp | not null | no | 
| `updated_at` | timestamp | not null | no |
* index on `username, unique: true`
* index on `email`, unique: true`
* index on `session_token, unique: true`
* `album_id` references `albums`

### `Artists` 
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `name` | string | not null, name of artist, unique | yes |
| `location` | string | not null, where artist is based | no | 
* index on `title, unique: true`

### `Albums`
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `title` | string | not null, name of the album | no |
| `description` | string | album description, supplied by artist/label | no |
| `credits` | string | album credits | no |
| `artist_id` | integer | not null, foreign key for artist that released the album | yes |
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
* index on `artist_id`
* `artist_id` references `artists`

### `Tracks`
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `title` | string | not null, name of the track | no |
| `track_number` | integer | not null, position of track w/r/t the album, unique | no |
| `artist_id` | integer | not null, foreign key for artist that released the track | yes |
| `album_id` | integer | not null, foreign key for album track belongs to | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
* index on `artist_id`
* `artist_id` references `artists`
* index on `album_id`
* `album_id` references `albums`

### `Purchases`
| Column Name | Data Type | Details | yes | 
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `user_id` | integer | not null, user album belongs to | yes |
| `album_id` | integer | album owned by user | yes |
| `created_at` | timestamp | --- | no | 
| `updated_at` | timestamp | --- | no |
* index on `user_id`
* `user_id` references `users`
* index on `album_id`
* `album_id` references `albums`


### `Carts` 
| Column Name | Data Type | Details | yes | 
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `user_id` | integer | not null, user cart belongs to | yes |
| `cart_items` | integer | item in the user's cart, unique | yes |
| `created_at` | timestamp | --- | no | 
| `updated_at` | timestamp | --- | no |
* index on `user_id`
* `user_id` references `users`
* index on `cart_item_id`
* `cart_item_id` references `cart items`

### `Cart Items` 
| Column Name | Data Type | Details | yes | 
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `cart_id` | integer | not null, user cart belongs to | yes |
| `album_id` | integer | album in the user's cart, unique | yes |
| `created_at` | timestamp | --- | no | 
| `updated_at` | timestamp | --- | no |
* index on `cart_id`
* `cart_id` references `carts`
* index on `album_id`
* `album_id` references `albums`

