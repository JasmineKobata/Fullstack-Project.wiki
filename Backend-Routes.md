## HTML
* `GET /`
## API Endpoints
### `users`
* `GET /api/users` - returns user information
* `POST /api/users/:id` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `trails`
* `GET /api/trails` - returns relevant trails
* `GET /api/trails/:id` - returns trail
### `parks`
* `GET /api/parks/:id` - returns park
### `reviews`
* `GET /api/trails/:id/reviews` - returns trail reviews
* `GET /api/users/:id/reviews` - returns user reviews
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review