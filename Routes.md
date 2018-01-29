## HTML
- ```GET /``` ```StaticPagesController#root```

## API Endpoints

### users
- ```GET /api/users/:id``` - user main page
- ```POST /api/users``` - sign up

### session
- ```POST /api/session``` - sign in
- ```DELETE /api/session``` - sign out

### stories
- ```GET /api/spots``` - gets spots for pages
- ```POST /api/spots``` - creates a new spot
- ```GET /api/spots/:id``` - shows a single spot
- ```PATCH /api/spots/:id``` - updates a spot
- ```DELETE /api/spots/:id``` - deletes a spot

### reviews
- ```POST /api/spots/:id/reviews``` - creates new review
- ```DELETE /api/reviews/:id``` - deletes a review



## Frontend Routes
- ```/signin```
- ```/signup```
- ```/spots/:userId``` - user main page
- ```/spots/new``` - create a new spot
- ```/spots/:spotId``` - show a single spot
- ```/spots/:spotId/edit``` - update a spot