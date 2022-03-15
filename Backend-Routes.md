# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `Users`
+ `GET /api/users` - returns the users that have written reviews for a specific business
+ `GET /api/users/:id` - returns a user's information, the reviews they have written
+ `POST /api/users` - sign up for a new user

### `Session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `Businesses`
+ `GET /api/businesses` - returns list of businesses that match the search criteria
+ `GET /api/businesses/:id` - returns information of a specific business

### `Reviews`
+ `GET /api/reviews/:id` - returns a specific review for a business
+ `POST /api/businesses/:id/reviews` - creates a new review for a specific business
+ `PATCH /api/reviews/:id` - allows user to update a review they have written
+ `DELETE /api/reviews/:id` - allows user to delete a review they have written

`Note:` reviews does not include a `GET` route because we will have these routes render the `api/businesses/show.json.jbuilder` view.
