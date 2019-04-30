## HTML
* `GET/StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns id and username of each User for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`
* `GET /api/session/:user_id` - returns all of the current user's servers
* `GET /api/session/:user_id/:server_id` - returns a single server that belongs to the current user

### `channel`
* `GET /api/session/:user_id/:server_id/:channel_id` - returns a single channel in the server that the current user is 
                                                       browsing
