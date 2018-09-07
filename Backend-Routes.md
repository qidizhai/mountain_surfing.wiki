# HTML
* GET / StaticPagesController#root 
# API Endpoints
## users
* GET  /api/users - returns the user information
* POST  /api/users - sign up
## session
* POST  /api/session - log in
* DELETE  /api/session - log out
## bookings
* POST /api/bookings - create a booking by user
* DELETE /api/bookings/:id - delete a booking 
## houses
* POST /api/houses - create a house
* DELETE /api/houses/:id - delete a house
* GET /api/houses/:id - display a house
* PATCH /api/houses/:id - edit a house
* GET /api/houses - return relevant houses
## reviews
* POST /api/reviews - create a review
* DELETE /api/reviews/:id - delete a review
* GET /api/reviews - return relevant houses
