
## HTML ##

* GET / StaticPagesController#root

## API Endpoints ##

### Users ###

* GET  /api/users - returns basic user information, followees, recent post
* POST /api/users - signing up

### Session ###

* GET    /api/session - log in
* DELETE /api/session - log out

### Posts ###

* GET    /api/posts - gets posts filtered by params
* GET    /api/post/:id - find post by id
* POST   /api/posts - submit a new post
* PUT    /api/post/:id - edit a post
* DELETE /api/post/:id - delete a post

### Likes ###

* POST   /api/likes - like a post
* DELETE /api/likes - unlike a post