# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - for all users in workspace & User Search
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `workspaces`
+ `GET /api/workspaces` - returns relevant workspaces for current_user
+ `GET /api/workspaces/:id` - returns workspace
+ `POST /api/workspaces` - creates a workspace
+ `PATCH /api/workspaces/:id` - edit a workspace

### `channels`
+ `GET /api/channel` - returns relevant channel for current_user & Channel Search
+ `GET /api/channels/:id` - returns channel
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:id` - edit a channel

### `messages`
+ `GET /api/messages` - returns all messages for current_channel (filtered by date?)
  + May not be necessary with WebSockets?
+ `POST /api/messages` - creates a message