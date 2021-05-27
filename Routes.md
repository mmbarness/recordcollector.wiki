###Users 
|    Prefix     |  Verb | URI Pattern                 | Controller #action                 | Notes |
| ----          | ---   | -----                       |  ---                               | ---   |
|api_users      | POST  |/api/users(.:format)         | /api/users#create {:format=>:json} | user sign-up post request |                  
|api_new_user   | GET   |/api/users/new(.:format)     | /api/users#new {:format=>:json} | user sign-up page | 
|api_edit_user  | GET   |/api/users/:id/edit(.:format)| /api/users#edit {:format=>:json} | edit account info http request? | 
|api_user       | GET   |/api/users/:id(.:format)     | /api/users#show {:format=>:json} | user homepage | 
|      -        | PATCH |/api/users/:id(.:format)     | /api/users#update {:format=>:json} | edit account page | 
|      -        | DELETE|/api/users/:id(.:format)     | /api/users#destroy {:format=>:json} | account deletion | 

###Session(login)
|    Prefix     |  Verb | URI Pattern                 | Controller #action| Notes |
| ----          | ---   | -----                       |  ---         | --- |
|new_session    | GET   |/api/session/new(.:format)   | sessions#new | -- |
|    session    | DELETE|/api/session(.:format)       | sessions#destroy | -- |
|      -        | POST  |/api/session(.:format)       | sessions#create | -- |