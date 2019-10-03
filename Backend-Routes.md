# Backend Routes

## HTML
* ```GET /``` ```StaticPagesController#root```
## API Endpoints
### ```users```
* ```GET /api/users``` - returns the user information
* ```POST /api/users``` - sign up
### ```sessions```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out
### ```listings```
* ```GET /api/listings``` - Returns a list of listings
* ```GET /api/listings/:id``` - Returns a specific listing
* ```POST /api/listings```- Creates a new listing
* ```PATCH /api/listing/:id``` - Edits an existing listing
* ```DELETE /api/listing/:id```- Removes an existing listing
### `bookings`
* ```GET /api/bookings``` - Returns all current and past bookings
* ```GET /api/bookings/:id``` - Returns a specific booking detail
* ```PATCH /api/bookings/:id``` - Update an existing booking
* ```DELETE /api/bookings/:id``` - Cancel current/active booking
### `reviews`
* ```GET /api/listing/:id/reviews``` - Returns all reviews for the selected listing
* ```POST /api/listing/:id/reviews``` - Create a new review

