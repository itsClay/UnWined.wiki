API Endpoints
=====

### `users`
- `GET api/users` - get information for index
- `GET api/users/:id` - get information for single user
- `POST api/users` - sign up a new user

### `session`
- `POST api/session` - create new session
- `DELETE api/session` - destroy current session

### `wines`

- `GET api/wines` - returns wines index
- `GET api/wines/:id` - returns specific wine
- `POST api/wines` - create a wine
- `PATCH api/wines/:id` - edit a current wine
- `DELETE api/wines/:id` - remove a wine

### `reviews`
- `GET api/reviews` - index of reviews (filter by recent) for feed
- `POST api/reviews` - make a review
- `PATCH api/reviews/:id` - edit a review
- `DELETE api/reviews/` - delete a review
- `GET api/users/:id/reviews` - get reviews by user

Frontend Routes
=====

- `/` - splash
- `/login`
- `/signup`
- `/dashboard` - main user profile / feed
- `/wines` - index of wines
- `/wines/new` - create a wine
- `/wines/:id` - shows a specific wine
