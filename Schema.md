
***
# Postgres Database Schema

***

### `users`
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `username`       |  string        | not null, unique, indexed  |
| `email`          |  string        | not null, unique, indexed  |  
| `password_digest`|  string        | not null                   |  
| `session_token`  |  string        | not null, indexed, unique  |  
| `created_at`     |  datetime      | not null                   |  
| `updated_at`     |  datetime      | not null                   |  

* index on `username, unique:true`
* index on `email, unique:true`
* index on `session_token, unique:true`
### `routes`
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `longitude`      |  double/decimal| not null,                  |
| `latitude`       |  double/decimal| not null                   |  
| `route name`     |  string        | not null, indexed          |  
| `uuid`           |  string        | not null, indexed, unique  |  
| `user_id`        |  integer       | not null, indexed          | 

* index on `route name`
* index on `uuid unique:true`
* index on `user id`
* the app is going to heavily rely on pusher as a navigation tool. This is a rails gem found:  https://pusher.com/tutorials/location-ruby-rails-googlemaps

### Workouts
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `user_id`        |  integer       | not null, indexed          |
| `route_id`       |  integer       | not null, indexed          |  
| `start_time`     |  datetime      | not null                   | 
| `end_time`       |  datetime      | not null                   | 

* index on `user_id`
* index on `route_id`
### User_Workouts
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `user_id`        |  integer       | not null, indexed          |
| `route_id`       |  integer       | not null, indexed          | 
* index on `user_id`
* index on `route_id`
### Comments
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `user_id`        |  integer       | not null, indexed          |
| `workout_id`     |  integer       | not null, indexed          | 
| `body`           |  text          | not null                   | 
* index on `user_id`
### User_comments
### Comments
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `user_id`        |  integer       | not null, indexed          |
| `comment_id`        |  integer    | not null, indexed          |
* index on `comment_id`
* index on `user_id`