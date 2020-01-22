Backend Routes

Users 
* Get /api/users 
* Post /api/users  -Sign up

Surf Spots
* Get /api/spots -Display all spots
* Get /api/spots/:id -Get a specific spot
* Post /api/spots -Create a surf spot
* Patch /api/spots/:id -Edit a surf spot
* Delete /api/spots/:id -Remove a surf spot

Reviews
* Get /api/spots/:id/reviews -Get all reviews for a spot
* Post /api/spots/:id/reviews -Make a review for a spot
* Patch /api/spots/:id/reviews/:reviewId -Edit a review
* Delete /api/spots/:id/reviews/:reviewId -Delete a review

Surf Sessions
* Get /api/sessions -Get all surf sessions
* Post /api/sessions - Write a new session
* Patch /api/sessions/:id -Edit a session
* Delete /api/sessions/:id -Delete a session