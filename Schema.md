** Users**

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

## comments

| column name | data type | details           |
|-------------|-----------|-------------------|
| post_id     | integer   | not null, indexed |
| user_id     | integer   | not null          |
| body        | text      | not null          |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |
