## Database Schema
## `users`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `username`  |  string  | not null, indexed |
| `email`     |  string  | not null, indexed, unique |
| `password_digest`  |  string  | not null |
| `session_token`   |  string  | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `teams`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `title`   | string | |not null |
| `url` | string | not null, unique |
| `channel_id`  |  integer  | not null, indexed |
| `member_id`     |  integer  | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `channels`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `title`   | string | |not null |
| `team_id`   | integer | |not null |
| `description` | string | allow null |
| `members`  |  string  | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `channel memberships`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `channel_id`  |  integer  | not null |
| `member_id`   |  integer  | not null |


## `direct messages`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `user_id`  |  string  | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


## `messages`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `user_id`  |  string  | not null, indexed |
| `channel_id`   | integer | | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `replies`

| column name | data type | details  |
|   :---    |  :---:    | :---    |
| `id`        |  integer  | not null, primary key |
| `user_id`  |  string  | not null, indexed |
| `message_id`   | integer | | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

