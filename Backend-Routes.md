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
* Get /api/users/:id/sessions -Get all surf sessions
* Post /api/users/:id/sessions -Write a new session
* Delete /api/users/:id/sessions/:sessionId -Delete a session

Favorites
* Get /api/users/:id/favorites -Get all of a user's favorites
* Get /api/spots/:id/favorites -Get all of a spot's favorites
* Post /api/spots/:id/favorites -Create a favorite for a particular spot
* Delete /api/spots/:id/favorites/:favoriteId -Delete a favorite for a particular spot