# Christagram Routes


# Frontend Routes
* /login - user login
* /signup - new user sign up
* /feed - user feed, homepage
* /users/:userId - user profile
* /users/:userId/edit - update user profile
* /posts/new - create a post
* /posts/:postId - show individual post
* /posts/:postId/edit - update a post

# HTML
GET / StaticPagesController#root

# API Endpoints
## session
* POST /api/session - log in
* DELETE /api/session - log out
## users
* follows
* * POST /api/users/:id/follows - current user follows a user
* * DELETE /api/users/:id/follows/:id - current user unfollows a user
* GET /api/users - returns the user information of posts feed and for the User Search feature
* POST /api/users - sign up
* GET /api/users/:id - user profile page

## posts
* likes
* * POST /api/posts/:id/likes - current user likes a post
* * DELETE /api/posts/:id/likes/:id - current user unlikes a post
* GET /api/posts - returns relevant posts
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

# comments
* POST /api/posts/:post_id/comments - comment on a post
* DELETE /api/comments/:comment_id - delete a comment