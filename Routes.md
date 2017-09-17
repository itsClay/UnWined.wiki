API Endpoints
=====

### `users`
- `GET api/users` - get information for sign in
- `POST api/users` - sign up a new user

### `wines`

- `GET api/wines` - returns wines index
- `GET api/wines/:id` - returns specific wine
- `POST api/wines` - create a wine
- `PATCH api/wines/:id` - edit a current wine
- `DELETE api/wines/:id` - remove a wine

### `reviews`
- `POST api/reviews` - make a review
- `DELETE api/reviews/` - delete a review

Frontend Routes
=====

- `/login`
- `/signup`
- `/` - main user profile / feed
- `/wines/` - index of wines
- `/wines/new` - create a wine
- `/wines/:id` - shows a specific wine
