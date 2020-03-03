# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `properties`
* `GET /api/properties` - returns properties based on search params
* `GET /api/properties/:id` - returns property
* `POST /api/properties` - creates a property
* `PATCH /api/properties/:id` - updates a property
* `DELETE /api/businesses/:id` - deletes a property
### `equestrians`
* `GET /api/equestrians` - returns portfolio based on search params
* `GET /api/equestrians/:id` - returns portfolio

