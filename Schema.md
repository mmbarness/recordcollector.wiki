# ## ### Documentation
## Schema
### Tags
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- | 
| `title` | string | --- | no |
| `artist_id` | integer | not null, foreign key for artists attached to a given tag, unique | yes |
| `track_id` | integer | not null, foreign key for tracks attached to a given tag, unique | yes | 
| `created_at` | timestamp | not null | yes | 
| `updated_at` | timestamp | not null | yes |
* index on `artist_id, unique: true`
* index on `track_id, unique: true`

### Labels
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `name` | string | name of label | yes? |
| `location` | string | where the label is based | no |
| `url` | string | website url | no |
| `artist_id` | integer | foreign key for artists on a label | yes |
| `album_id` | integer | foreign key for albums released by the label | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |

### Artists 
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `title` | string | name of artist | yes |
| `location` | string | where artist is based | no | 
| `label_id` | integer | label artist is signed to | yes |
| `album_id` | integer | album released by artist | yes |

### Albums
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `title` | string | name of the album | no |
| `description` | string | album description, supplied by artist/label | no |
| `credits` | string | album credits | no |
| `artist_id` | integer | foreign key for artist that released the album | yes |
| `label_id` | integer | foreign key for label that released the album | yes |
| `tag_id` | integer | foreign key for tags attached to the record by the artist/label | yes | 
| `track_id` | integer | foreign key for tracks that are on the album | yes | 
| `user_id` | integer | foreign key for tracking users that have purchased the album | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |

### Tracks
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `title` | string | name of the track | no |
| `track_number` | integer | position of track w/r/t the album | no |
| `artist_id` | integer | foreign key for artist that released the track | yes |
| `album_id` | integer | foreign key for album track belongs to | yes | 
| `user_id` | integer | foreign key for tracking users that have purchased the album | yes | 
| `tag_id` | integer | foreign key for tags attached to the track by the artist/label, maybe also implicitly by album association | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |

### Users 
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| `username` | string | --- | yes |
| `email` | string | --- | yes |
| `password_digest` | string | --- | no? |
| `session_token` | string | --- | no? |
| `album_id` | integer | foreign key for albums purchased by a user | yes |
| `track_id` | integer | foreign key for tracks purchased by a user | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |

### Artist/User Follows 
| Column Name | Data Type | Details | yes |
| --- | --- | --- | --- |
| `artist_id` | integer | the label a user follows | 
| `user_id` | integer | user that follows a given label | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |
 
### Carts 
| Column Name | Data Type | Details | yes | 
| --- | --- | --- | --- |
| `user_id` | integer | user cart belongs to | yes |
| `album_id` | integer | album in the user's cart | yes |
| `track_id` | integer | track in the user's cart | yes | 
| `created_at` | timestamp | --- | yes | 
| `updated_at` | timestamp | --- | yes |

