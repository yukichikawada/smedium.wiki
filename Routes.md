# Frontend Routes
### users
* ```/login```
* ```/signup```
* ```/home```
* ```/users/:id```
* ```/stories/new```
* ```/stories/:id```
* ```/stories/:id/edit```
# API Endpoints

### users
* ```POST /api/users``` - sign up
* ```GET /api/users``` - returns User on search

### session
* ```POST /api/login``` - login
* ```DELETE /api/logout``` - logout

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
* ```POST /api/likes```
* ```DELETE /api/likes```

### BONUS
### categories
GET, POST, DELETE

### bookmarks
GET, POST, DELETE