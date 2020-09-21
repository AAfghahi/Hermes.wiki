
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
| `birthday`       |  datetime      | not null                   | 
| `session_token`  |  string        | not null                   |  
| `first_name`     |  string        | not null                   | 
| `last_name`      |  string        | not null                   | 
| `gender`         |  string        | not null                   | 
| `age`            |  datetime      | not null, indexed, unique  |
| `weight`         |  integer       | not null, indexed, unique  |
| `height`         |  integer       | not null, indexed, unique  | 
| `location`       |  double/decimal| not null                   | 
| `created_at`     |  datetime      | not null                   |  
| `updated_at`     |  datetime      | not null                   | 

* index on `username, unique:true`
* index on `email, unique:true`
* index on `session_token, unique:true`
* gender will have a list of choices.
### `routes`
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `start_longitude`|  double/decimal| not null,                  |
| `start_latitude` |  double/decimal| not null                   |
| `end_longitude`  |  double/decimal| not null,                  |
| `end_latitude`   |  double/decimal| not null                   |    
| `route name`     |  string        | not null, indexed          | 
| `activity_type`  |  string        | not null, indexed          |  
| `description`    |  text          | not null, indexed          | 
| `distance`       |  integer       | not null, indexed          |
| `elevation`      |  integer       | not null, indexed          |
| `estimated_time` |  datetime      | not null, indexed          |  
| `user_id`        |  integer       | not null, indexed          | 
| `created_at`     |  datetime      | not null                   |  
| `updated_at`     |  datetime      | not null                   | 

* index on `route name`
* index on `uuid unique:true`
* index on `user id`
* the app is going to heavily rely on pusher as a navigation tool. This is a rails gem found:  https://pusher.com/tutorials/location-ruby-rails-googlemaps

### `workouts`
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `route_id`       |  integer       | not null, primary key      |
| `user_id`        |  integer       | not null, indexed          |
| `route_id`       |  integer       | not null, indexed          |  
| `duration`       |  datetime      | not null                   | 
| `distance`       |  integer       | not null, indexed          |
| `elevation`      |  integer       | not null, indexed          |
| `sport`          |  string        | not null, indexed          |
| `description`    |  text          | not null, indexed          | 
| `workout_time`   |  datetime      | not null, indexed          |
| `created_at`     |  datetime      | not null                   |  
| `updated_at`     |  datetime      | not null                   | 

* index on `user_id`
* index on `route_id`
### `comments`
| **column name**  |  **data type** | **details**                |
|------------------|----------------|----------------------------
| `id`             |  integer       | not null, primary key      |
| `user_id`        |  integer       | not null, indexed          |
| `workout_id`     |  integer       | not null, indexed          | 
| `body`           |  text          | not null                   | 
| `created_at`     |  datetime      | not null                   |  
| `updated_at`     |  datetime      | not null                   | 
* index on `user_id`
