## Database Schema
## `users`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `username`  |  string  | not null, indexed |
| `email`     |  string  | not null, indexed, unique |
| `avatar_url` | string | not null |
| `password_digest`  |  string  | not null |
| `session_token`   |  string  | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on email, session token, and username

## `workspace`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `title`   | string | not null |
| `url` | string | not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

*index on channel id

## `channels`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `title`   | string | not null |
| `description` | string | allow null |
| `users`  |  string  | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `channel memberships`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `channel_id`  |  integer  | not null, indexed, foreign key |
| `user_id`   |  integer  | not null, indexed, foreign key |
| `permission_level` | integer | not null |
* index on foreign keys for fast searching of users and channels
* permission level can only range from 1-3, 1 being owner level/creator

## `workspace memberships`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `workspace_id`  |  integer  | not null, indexed, foreign key |
| `user_id`   |  integer  | not null, indexed, foreign key |
| `permission_level` | integer | not null |
* index on foreign keys for fast searching of workspace
* permission level can only range from 1-3, 1 being owner level/creator

## `direct messages`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `user_id`  |  string  | not null, indexed, foreign key |
| `message_id` | integer | not null, indexed, foreign_key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* indexed on user id for fast searching to message user

## `messages`

| column name | data type | details  |
|   :---    |  :---:    | :---     |
| `id`        |  integer  | not null, primary key |
| `user_id`  |  string  | not null, indexed, foreign key |
| `body`  |  text  | not null |
| `parent_message_id` |  integer | optional, indexed, foreign key |
| `channel_id`   | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* indexed on user and channel ids for fast searching of specific messages
* can optionally have a parent message for replying to a message
