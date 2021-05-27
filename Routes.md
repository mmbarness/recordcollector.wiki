### Users 
|    Prefix     |  Verb | URI Pattern                 | Controller #action                 | Notes |
| ----          | ---   | -----                       |  ---                               | ---   |
|api_users      | POST  |/api/users(.:format)         | /api/users#create {:format=>:json} | user sign-up post request |                  
|api_new_user   | GET   |/api/users/new(.:format)     | /api/users#new {:format=>:json} | user sign-up page | 
|api_edit_user  | GET   |/api/users/:id/edit(.:format)| /api/users#edit {:format=>:json} | edit account info http request? | 
|api_user       | GET   |/api/users/:id(.:format)     | /api/users#show {:format=>:json} | user homepage | 
|      -        | PATCH |/api/users/:id(.:format)     | /api/users#update {:format=>:json} | edit account page | 
|      -        | DELETE|/api/users/:id(.:format)     | /api/users#destroy {:format=>:json} | account deletion | 

### Session(login)
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|new_session    | GET   |/api/session/new(.:format)   | sessions#new | -- |
|    session    | DELETE|/api/session(.:format)       | sessions#destroy | -- |
|      -        | POST  |/api/session(.:format)       | sessions#create | -- |

### Tags
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|api_tags       | POST  |/api/tags(.:format)          | /api/tags#create {:format=>:json} | add a new tag | 
|api_tag        | GET   |/api/tags/:id(.:format)      | /api/tags#show {:format=>:json} | tag page w/ links to artists |

### Labels
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|api_labels     | POST   |/api/labels(.:format)        |  /api/labels#create {:format=>:json} | add a label |  
|api_new_label  | GET    |/api/labels/new(.:format)    |  /api/labels#new {:format=>:json} | new label form page | 
|api_label      | GET    |/api/labels/:id(.:format)    |  /api/labels#show {:format=>:json} | label show page | 
| -             | DELETE |/api/labels/:id(.:format)    |  /api/labels#destroy {:format=>:json} | delete label | 

### Artists  
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|api_artists    | POST   |/api/artists(.:format)         | /api/artists#create {:format=>:json} | new artist http request | 
|api_new_artist | GET    |/api/artists/new(.:format)     | /api/artists#new {:format=>:json} | new artist signup page | 
|api_edit_artist| GET    |/api/artists/:id/edit(.:format)| /api/artists#edit {:format=>:json} | edit artist page |
|api_artist     | GET    |/api/artists/:id(.:format)     | /api/artists#show {:format=>:json} | artist show page | 
|     -         | PATCH  |/api/artists/:id(.:format)     | /api/artists#update {:format=>:json} | edit artist http request |
|     -         | DELETE |/api/artists/:id(.:format)     | /api/artists#destroy {:format=>:json} | delete artist | 
### Albums  
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|api_albums     | GET    |/api/artists/:id/albums(.:format)          | /api/artists/:id/albums#index {:format=>:json} | artist discography | 
|      -        | POST   |/api/artists/:id/albums(.:format)          | /api/artists/:id/albums#create {:format=>:json} | new album http request | 
|api_new_album  | GET    |/api/artists/:id/albums/new(.:format)      | /api/artists/:id/albums#new {:format=>:json} | album show page | 
|api_edit_album | GET    |/api/artists/:id/albums/:id/edit(.:format) | /api/artists/:id/albums#edit {:format=>:json} | album edit page | 
|api_album      | GET    |/api/artists/:id/albums/:id(.:format)|/api/artists/:id/albums#show {:format=>:json} | album show page - where the magic happens|  
|       -        |  PATCH | /api/artists/:id/albums/:id(.:format)     |  /api/artists/:id/albums#update {:format=>:json} | edit album http request | 
|       -        |  DELETE| /api/artists/:id/albums/:id(.:format)     |  /api/artists/:id/albums#destroy {:format=>:json} | delete album | 

### Tracks 
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|api_tracks     | POST   |/api/artists/:id/albums/:id/tracks(.:format)  |  /api/artists/:id/albums/:id/tracks#create {:format=>:json} | new track http req |
|api_track      | DELETE |/api/artists/:id/albums/:id/tracks/:id(.:format) |   /api/artists/:id/albums/:id/tracks#destroy {:format=>:json} | -- |

### Root 
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|root  |    GET  |  /  |       --           |      static_pages#root| --|
