## Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| img_url         | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on session_token, unique: true

## Comments

| column name | data type | details           |
|-------------|-----------|-------------------|
| post_id     | integer   | not null, indexed |
| user_id     | integer   | not null          |
| body        | text      | not null          |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
* index_comments on post_id

## Follows

| column name | data type | details  |
|-------------|-----------|----------|
| followee_id | integer   | not null |
| follower_id | integer   | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* index_follows on followee_id and follower_id, unique: true

## Likes

| column name | data type | details  |
|-------------|-----------|----------|
| user_id     | integer   | not null |
| post_id     | integer   | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* index_likes on post_id and user_id, unique: true

## Posts

| column name        | data type | detail   |
|--------------------|-----------|----------|
| body               | text      |          |
| user_id            | integer   | not null |
| created_at         | datetime  | not null |
| updated_at         | datetime  | not null |
| image_file_name    | string    |          |
| image_content_type | string    |          |
| image_file_size    | integer   |          |
| image_updated_at   | datetime  |          |
* index_posts on post_id 