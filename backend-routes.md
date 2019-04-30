# HTML
```GET /``` ```StaticPagesController#Root```

# API Endpoints
### ```users```
* ```GET /api/users``` - returns an index of all users that can be used for the search feature
* ```GET /api/user/:id``` - returns the user and their channel page
* ```POST /api/users``` - new user sign-up
* ```GET /api/user/:id/followers``` - returns a directory of all users that are following this user
* ```GET /api/user/:id/following``` - returns a directory of all users that the specified user is following
* ```GET /api/user/:id/videos``` - returns a directory of all of a users past videos


### ```session```
* ```POST /api/session``` - user log-in
* ```DELETE /api/session``` - user log-out

### ```games```
* ```GET /api/games``` - fetches a list of all games that currently have content and returns it for use in the games index. Will also be used for the search functionality
* ```GET /api/game/:id``` - will return a directory page for the specified game, displaying all live streams

### ```videos```
* ```GET /api/videos/:id``` - returns a video show page