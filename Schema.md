# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed         |
| `img_url`         | string    | not null, w/ default(s)   |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ indexed on `username`, unique: true
+ indexed on `email`, unique: true
+ indexed on `session_token`, unique: true
* has_many :messages
* has_many :channel_memberships, through subscriptions
* has_many :subscriptions
* has_many :workspace_memberships, through subscriptions
  
## `messages`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `channel_id`         | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ indexed on `author_id`
+ indexed on `channel_id`
* belongs_to :user, as `author_id`
* belongs_to :channel, as `channel_id`
  
## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `description`     | string    | not null                       |
| `img_url`         | string    | not null, w/ default(s)        |
| `is_dm`           | boolean   | not null, default false        |
| `workspace_id`    | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ indexed on `workspace_id`
* has_many :users, through subscriptions
* has_many :messages
* has_many :subscriptions
* belongs_to :workspace, as `workspace_id`

## `subscriptions`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `member_id`          | integer   | not null, foreign key, indexed |
| `subscribable_id`    | integer   | not null, foreign key, indexed |
| `subscribable_type`  | string    | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ indexed on [`subscribable_id`, `subscribable_type`, `member_id`], unique: true
+ indexed on `member_id`
+ `subscribable_id` and `subscribable_type` are a polymorphic association
* belongs_to :user, as `member_id`
* belongs_to :channel, as `channel_id`
* belongs_to :workspace, as `workspace_id`

## `workspaces`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `img_url`         | string    | not null, w/ default(s)        |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ has_many :channels
+ has_many :subscriptions
+ has_many :users, through :subscriptions