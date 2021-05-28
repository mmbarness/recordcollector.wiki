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
| `title` | string | not null, name of artist, unique | yes |
| `location` | string | not null, where artist is based | no | 
| `label_id` | integer | label artist is signed to | yes |
| `album_id` | integer | album released by artist | yes |
* index on `title, unique: true`
* `label_id` references `labels`
* index on `label_id, unique: true`
* `album_id` references `albums`
* index on `album_id, unique: true`

### `Albums`
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `title` | string | not null, name of the album | no |
| `description` | string | album description, supplied by artist/label | no |
| `credits` | string | album credits | no |
| `artist_id` | integer | not null, foreign key for artist that released the album | yes |
| `label_id` | integer | foreign key for label that released the album | yes |
| `tag_id` | integer | foreign key for tags attached to the record by the artist/label | yes | 
| `track_id` | integer | not null, foreign key for tracks that are on the album | yes | 
| `user_id` | integer | foreign key for tracking users that have purchased the album | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
* index on `artist_id`
* `artist_id` references `artists`
* index on `label_id`
* `label_id` references `labels`
* index on `tag_id`
* `tag_id` references `tags`
* index on `track_id`
* `track_id` references `tracks`
* index on `user_id`
* `user_id` references `users`

### `Tracks`
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `title` | string | not null, name of the track | no |
| `track_number` | integer | not null, position of track w/r/t the album, unique | no |
| `artist_id` | integer | not null, foreign key for artist that released the track | yes |
| `album_id` | integer | not null, foreign key for album track belongs to | yes | 
| `tag_id` | integer | foreign key for tags attached to the track by the artist/label, maybe also implicitly by album association | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
* index on `artist_id`
* `artist_id` references `artists`
* index on `album_id`
* `album_id` references `albums`
* index on `tag_id`
* `tag_id` references `tags`

### `Tags`
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- | 
| `id` | integer | not null, primary key | yes | 
| `title` | string | --- | no |
| `artist_id` | integer | not null, foreign key for artists attached to a given tag, unique | yes |
| `track_id` | integer | foreign key for tracks attached to a given tag, unique | yes | 
| `created_at` | timestamp | not null | no | 
| `updated_at` | timestamp | not null | no |
* index on `artist_id, unique: true`
* index on `track_id, unique: true`

### `Labels`
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `name` | string | name of label | yes? |
| `location` | string | where the label is based | no |
| `url` | string | website url | no |
| `artist_id` | integer | foreign key for artists on a label | yes |
| `album_id` | integer | foreign key for albums released by the label | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
* index on `name`?
* index on `artist_id` 
* `artist_id` references `artists`
* index on `album_id` 
* `album_id` references `albums`

### `Artist/User Follows` 
| Column Name | Data Type | Details | yes |
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `artist_id` | integer | not null, the label a user follows | 
| `user_id` | integer | not null, user that follows a given label | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
* index on `artist_id`
* `artist_id` references `artists`
* index on `user_id`
* `user_id` references `users`
 
### `Carts` 
| Column Name | Data Type | Details | yes | 
| --- | --- | --- | --- |
| `id` | integer | not null, primary key | yes | 
| `user_id` | integer | not null, user cart belongs to | yes |
| `album_id` | integer | album in the user's cart, unique | yes |
| `track_id` | integer | track in the user's cart, unique | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
* index on `user_id`
* `user_id` references `users`
* index on `album_id`
* `album_id` references `albums`
* index on `track_id`
* `track_id` references `tracks`



