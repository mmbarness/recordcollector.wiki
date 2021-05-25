# ## ### Documentation
## Schema
### Tags
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- | 
| title | string | --- | no |
| artist_id | integer | foreign key for artists attached to a given tag | yes |
| track_id | integer | foreign key for  tracks attached to a given tag | yes | 
| created_at | timestamp | --- | yes | 
| updated_at | timestamp | --- | yes |

### Labels
| Column Name | Data Type | Details | index? |
| --- | --- | --- | --- |
| location | string | where the label is based | no |
| url | string | website url | no |
| artist_id | integer | foreign key for artists on a label | yes |
| album_id | integer | foreign key for albums released by the label | yes | 
| user_id | integer | foreign key for users that follow the label- bonus? | yes | 
| created_at | timestamp | --- | yes | 
| updated_at | timestamp | --- | yes |


