### HTML

`GET / StaticPagesController#root`

### API Endpoints

### `user`

* `GET /api/users` - returns the users information
* `GET /api/user/:id` - returns a specific user
* `POST /api/users` - sign u

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `workspace`

* `GET /api/workspaces/:id` - returns info for specific workspace
* `POST /api/workspaces` - return a new workspace
* `PATCH /api/workspaces/:id` - return an edited workspace

### `channel`

* `GET /api/channels/:id` - returns info for a speciic channel
* `POST /api/channels` - return a new channel
* `PATCH /api/channels/:id` - return an edited channel

### `workspace memberships`

* `POST /api/workspace_memberships` - add a user to workspace
* `DELETE /api/workspace_memberships` - remove a user from the workspace

### `channel memberships`

* `POST /api/channel_memberships` - add a user to channel
* `DELETE /api/channel_memberships` - remove a user from the channel

### `messages`

* `GET /api/messages` - get all messages for specific channel
* `POST /api/messages` - creat a new message
* `PATCH /api/messages/:id` - update a specific message
* `DELETE /api/messages/:id` - delete a specific message

