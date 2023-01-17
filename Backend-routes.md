# Backend Routes 

## HTML 

* ```GET``` / - ```StaticPagesController#root```

## API Endpoints

### ```users```
* ```GET /api/users/:id``` - returns the user profile
* ```POST /api/users``` - sign up

### ```session```
* ```GET /api/session``` - restore session
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out

### ```post```
* ```GET /api/post``` - returns the most recent post 
* ```GET /api/post/:id``` - returns post
* ```POST /api/post``` - creates a post
* ```PATCH /api/post/:id``` - edit a post
* ```DELETE /api/post/:id``` - remove a post

###```nested comments```
* ```GET /api/post/post_id/comments``` - returns all the comments of a specific post
* ```GET /api/post/post_id/comments/:id``` - returns a specific comment of a specific post
* ```POST /api/post/post_id/comments``` - creates a comment in a specific post
* ```PATCH /api/posts/:post_id/comments/:id``` - edit a specific comment of a specific post
* ```DELETE /api/posts/:post_id/comments/:id``` - remove a specific comment of a specific post

### ```comments``` 
* ```GET /api/comments``` - returns all the comments 
* ```GET /api/comments/:id``` - returns a comment 
* ```POST /api/comments``` - creates a comment
* ```PATCH /api/comments/:id``` - edit a comment
* ```DELETE /api/comments/:id``` - remove a comment

### ```likes```
* ```POST /api/likes``` - like a post
* ```DELETE /api/likes/:id``` - unlike a post

### ```follows```
* ```POST /api/follows``` - follow a user
* ```DELETE /api/follows/:id``` - unfollow a user 
 