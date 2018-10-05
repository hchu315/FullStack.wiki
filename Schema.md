# users

column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
username    | string    | not null, indexed
email       | string    | not null
full_name   | string    |
bio         | string    |
password_digest | string | not null
session_token   | string | not null, indexed
created_at      | datetime | not null
updated_at      | datetime | not null

* index on username, unique: true
* index on session_token, unique: true

# likes

column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
image_id    | integer   | not null, indexed, foreign key
like        | boolean   | not null, default: false
created_at  | datetime  | not null
updated_at  | datetime  | not null

* user_id references users
* image_id references images
* index on [:image_id, :user_id], unique: true
* index on :user_id, unique: true

# images

column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
image_file_name  | string    | not null
image_caption | string  |
created_at  | datetime  | not null
updated_at  | datetime  | not null

* user_id references users
* index on user_id, unique: true

# comments

column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
body        | text      | not null
created_at  | datetime  | not null
updated_at  | datetime  | not null

* user_id references users
* index on user_id, unique: true

# follows

column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
follower_id | integer   | not null, indexed, foreign key
created_at  | datetime  | not null
updated_at  | datetime  | not null

* user_id references users
* follower_id references users
* index on user_id, unique: true
* index on follower_id, unique: true

# stories

column name | data type | details
------------|-----------|---------
id          | integer   | not null, primary key
user_id     | integer   | not null, indexed, foreign key
video_url   | string    | not null, indexed
file_size   | integer   | not null
created_at  | datetime  | not null
updated_at  | datetime  | not null

* user_id references users
* index on user_id, unique: true
* index on video_url, unique: true