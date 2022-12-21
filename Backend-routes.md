# Backend Routes 

## HTML 

* ```GET``` / - ```StaticPagesController#root```

## API Endpoints

### ```users```
* ```GET /api/users``` - returns the user profile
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

### ```comments``` 
* ```GET /api/post/comments``` - returns all the comments from a post
* ```POST /api/post``` - creates a comment
* ```PATCH /api/post/:id``` - edit a comment
* ```DELETE /api/post/:id``` - remove a comment

### ```likes```
* ```POST /api/likes``` - like a post
* ```DELETE /api/likes/:id``` - unlike a post
 