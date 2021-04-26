# API Routes
- This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

## Spots - A logged in user can create, edit, and delete their own spots 
#### POST /api/spots
#### PUT /api/spots/:id
#### DELETE /api/spots/:id

## Bookings - A logged in user can create, edit, and delete their own bookings
### POST /api/bookings/bookerId
### PUT /api/bookings/bookerId
### DELETE /api/bookings/bookerId

## Reviews - A logged in user can create, and delete their own reviews
### POST /api/spots/:id/reviews
### DELETE /api/spots/:id/reviews/:id