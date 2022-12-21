## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `profile picture` |           |                           |
| `bio`             | string    |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on username, unique: true
+ index on email, unique: true
+ index on session_token, unique: true
+ has_many followers
+ has_many likes
+ has_many pictures
+ follower_id belongs_to users

## `post`

column name | data type | details
-- | -- | --
id | bigint | not null, primary key
user_id | bigint | not null, indexed, foreign key
title | text |  
created_at | datetime | not null
updated_at | datetime | not null

+ user_id references users
+ index on author_id
+ belongs_to user 
+ has_many likes
+ has_many comments



## `likes`

column name | data type | details
----------- | --------- | ---------
id          | bigint    | not null, primary key
post_id     |           | not null
user_id     | bigint    | not null, indexed, foreign key
created_at  | datetime  | not null
updated_at  | datetime  | not null

+ user_id references users
+ index on author_id
+ belongs_to user 
+ belonsg_to comment 


## `follows`

column name | data type | details
----------- | --------- | ---------
id          | bigint    | not null, primary key
user_id     | bigint    | not null, indexed, foreign key
follower_id | bigint    | not null, indexed, foreign key
created_at  | datetime  | not null
updated_at  | datetime  | not null

+ user_id references users 
+ follower_id references users
+ user has many followers



## `comments`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | string    | not null, indexed, foreign key |
| `post_id`         | string    | not null, indexed, foreing key |
| `parent_id`       | string    |              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ belongs to post
+ has_many likes
+ has_many comments
+ user_id references users
+ post_id references posts
+ parent_id belongs to comment 




