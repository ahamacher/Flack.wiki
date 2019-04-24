### `users`

| column name      | data type | details                        |
|:-----------------|:----------|:-------------------------------|
| `id`             | integer   | not null, primary key          |
| `email`          | string    | not null, indexed, unique      |
| `username`       | string    |                                |
| `password_digest`| string    |                                |
| `session_token`  | string    | not null, indexed, unique      |
| `workspace_id`   | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `workspace_id` references `workspaces`

### `workspaces`

| column name        | data type | details                        |
|:-------------------|:----------|:-------------------------------|
| `id`               | integer   | not null, primary key          |
| `name`             | string    | not null                       |
| `primary_owner_id` | integer   | not null, indexed, foreign key |
| `url`              | string    | not null, indexed, unique      |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |

* index on `email, unique: true`
* index on `primary_owner_id, unique: true`
* index on `url, unique: true`
* `primary_owner_id` references `users`

### `channels`

| column name    | data type | details                        |
|:---------------|:----------|:-------------------------------|
| `id`           | integer   | not null, primary key          |
| `workspace_id` | integer   | not null, indexed, foreign key |
| `user_id`      | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* index on `workspace_id, unique: true`
* index on `user_id, unique: true`
* `workspace_id` references `workspaces`
* `user_id` references `users`

### `messages`

| column name         | data type | details                        |
|:--------------------|:----------|:-------------------------------|
| `id`                | integer   | not null, primary key          |
| `channel_id`        | integer   | not null, indexed, foreign key |
| `parent_id`         | integer   | indexed, foreign key           |
| `body`              | text      | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* index on `channel_id, unique: true`
* index on `parent_id, unique: true`
* `parent_id` references `messages`
* `channel_id` references `channel`

### `default_channels`

| column name    | data type | details                        |
|:---------------|:----------|:-------------------------------|
| `id`           | integer   | not null, primary key          |
| `channel_id`   | integer   | not null, indexed, foreign key |
| `workspace_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* joins `workspaces` and `channels`
* index on `channel_id`
* index on `workspace_id`


