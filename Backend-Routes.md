### HTML

`GET / StaticPagesController#root`

### API Endpoints

### `user`

* `GET /api/users` - returns the users information
* `GET /api/user/:id` - returns a specific user
* `POST /api/users` - sign u

### `session`

* `POST /api/session` - log in
* `DELETE /api/session/:id` - log out

### `workspace`

* `GET /api/workspaces/:id` - returns info for specific workspace
* `POST /api/workspaces` - return a new workspace
* `PATCH /api/workspaces/:id` - return an edited workspace
* `DELETE /api/workspaces/:id` - remove a  specific workspace

### `channel`

* `GET /api/channels/:id` - returns info for a specific channel
* `POST /api/channels` - return a new channel
* `PATCH /api/channels/:id` - return an edited channel
* `DELETE /api/channes/:id` - remove a  specific channel

### `workspace memberships`

* `POST /api/workspace_memberships` - add a user to workspace
* `DELETE /api/workspace_memberships/:user_id` - remove a user from the workspace

### `channel memberships`

* `POST /api/channel_memberships` - add a user to channel
* `DELETE /api/channel_memberships` - remove a user from the channel
* `DELETE /api/channel_memberships/:user_id` - remove a user from the channel

### `messages`

* `GET /api/messages` - get all messages for specific channel
* `GET /api/messages/:id` - get a specific message in a channel
* `POST /api/messages` - create a new message
* `PATCH /api/messages/:id` - update a specific message
* `DELETE /api/messages/:id` - delete a specific message

