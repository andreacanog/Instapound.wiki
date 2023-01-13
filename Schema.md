## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null                  |
| `bio`             | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on username, unique: true
+ index on session_token, unique: true
+ has_many followers
+ has_many posts
+ has_many likes
+ has_many followers
+ has_many follows


## `post`

column name | data type | details
-- | -- | --
`id` | bigint | not null, primary key
`user_id` | bigint | not null, indexed, foreign key
`title` | text |  
`created_at` | datetime | not null
`updated_at` | datetime | not null

+ user_id references users
+ belongs_to user 
+ has_many likes
+ has_many comments
+ has_one_attached photo


## `likes`

column name | data type | details
----------- | --------- | ---------
`id`         | bigint    | not null, primary key
`post_id`     |           | not null, indexed, foreign key
`user_id`     | bigint    | not null, indexed, foreign key
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null

+ user_id references users
+ post_id references posts
+ belongs_to user 
+ belongs_to post 


## `follows`

column name | data type | details
----------- | --------- | ---------
`id `         | bigint    | not null, primary key
`followee_id` | bigint    | not null, indexed, foreign key
`follower_id` | bigint    | not null, indexed, foreign key
`created_at`  | datetime  | not null
`updated_at`  | datetime  | not null

+ followee_id references users 
+ follower_id references users
+ [followee_id, follower_id] is unique
+ belongs_to user
+ belongs_to followee



## `comments`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | string    | not null, indexed, foreign key |
| `post_id`         | string    | not null, indexed, foreing key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ belongs_to post
+ belongs_to user
+ user_id references users
+ post_id references posts




