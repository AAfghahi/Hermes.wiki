# HTML
***
* `GET/ StaticPagesController#root`
# API Endpoints

***
### `users`
* `GET /api/users` - Finds the user, and returns their routes, workouts, and has a user search feature 
* `POST /api/users` - Lets a new user sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `routes`
* `GET /api/routes` - returns routes that a user has 
* `GET /api/routes/:id` - returns a specific route
* `POST /api/routes` - creates a route
* `PATCH /api/routes/:id` - edit a route
* `DELETE /api/routes/:id` - delete a route
### `workouts`
* `POST /api/workouts` - create a new workout
* `DELETE /api/workouts` - delete a workout
### `workout_comments`
* `POST /api/workouts/:id/comments` - create a new comment
* `DELETE /api/workouts/:id/comments` - delete a comment



