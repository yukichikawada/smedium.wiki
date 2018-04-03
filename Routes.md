# Frontend Routes
* ```/home``` - thematic lists of filtered stories
* ```/:username``` - profile page
* ```/newStory```
* ```/username/:storySlug``` - story page
* ```/username/:storySlug/edit```
* ```/:username/followers``` - list of followers for user
* ```/:username/following``` - list of follows for user
* BONUS ```/topic/:category``` - sorted stories
# API Endpoints

### users
* ```POST /api/users``` - sign up
* ```GET /api/users``` - returns User on search

### session
* ```POST /api/session``` - login
* ```DELETE /api/session``` - logout

### stories
* ```GET /api/stories``` - get stories (filtered by ```data```/```params```)
* ```POST /api/stories``` - create story
* ```GET /api/stories/:id``` - get one story
* ```PATCH /api/stories/:id``` - edit story
* ```DELETE /api/stories/:id``` - delete story

### comments
* ```GET /api/stories/:id/comments``` - get comments of story
* ```POST /api/stories/:id/comments``` - create comment on story
* ```DELETE /api/stories/:id/comments/:id``` - delete comment on story

### followers
* ```GET /api/following/:followererId``` - get follows of userId
* ```POST /api/following/:userId``` - add ```currentUser.id``` to ```:userId``` list of followers
* ```DELETE /api/following/:userId``` - delete ```currentUser.id``` to ```:userId``` list of followers

### likes
* ```GET /api/likes/:userId``` - get all likes made by user
* ```POST /api/likes``` - create like
* ```DELETE /api/likes``` - delete like

# HTML
* ```GET /``` - StaticPagesController#root

### BONUS
### categories
GET, POST, DELETE

### bookmarks
GET, POST, DELETE