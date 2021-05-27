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

