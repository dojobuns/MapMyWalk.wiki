# Postgres Database Schema

# **users**

| Column Name  | Data Type | Details |
| ------------- | -------- |--------- |
| id           | integer   | not null, primary key |
| username      | string   | not null, indexed, unique |
| email         | string   | not null, indexed, unique |
| first_name    | string   | not null |
| last_name     | string   | not null |
| gender        | string   | not null |
| weight        | integer  | not null |
| height        | integer  | not null |
| age           | integer  | not null |
| password_digest| string   | not null |
| session_token | string   | not null, indexed, unique |
| created_at     | datetime | not null |
| updated_at     | datetime | not null |
* indexed on username, unique: true
* indexed on email, unique: true
* indexed on session_token, unique: true

# **cheers**

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id        | integer | not null, primary key |
| cheerer_id | integer    | not null, indexed |
| post_id **(review 3)** | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* cheerer_id references user
* post_id references walk
* indexed on [:author_id, :post_id]

# **comments**

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| commenter_id     | integer   | not null, indexed, foreign key |
| post_id **(review 3)**    | integer   | not null, indexed, foreign key |
| body        | string    | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* commenter_id references user
* post_id references walk
* indexed on [:commenter_id, :post_id]

# **walks**

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| walker_id   | integer   | not null, indexed, foreign key |
| map         | string    | not null |
| start_lat   | float     | not null |
| start_long  | float     | not null |
| end_lat     | float     | not null |
| end_long    | float     | not null |
| duration    | integer   | not null |
| distance    | integer   | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* walker_id references user
* indexed on walker_id

# **posts (review 3)**

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| walker_id   | integer   | not null, indexed, foreign key |
| walk_id     | integer   | not null, indexed, foreign key |
| title       | string    | not null |
| body        | string    | |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* walker_id references users
* walk_id references walks
* indexed on [:walker_id, :walk_id]

# **favorite_walks**

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| favorite_walk_id | integer | not null, indexed, foreign key |
| walker_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* favorite_walk_id references walk
* walker_id references user
* indexed on [:favorite_walk_id, :walker_id]

# **friends**

| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed, foreign key |
| friend_id   | integer   | not null, indexed, foreign key |
| status      | string    | not null, default: 'pending' |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |
* user_id references user
* friend_id references user