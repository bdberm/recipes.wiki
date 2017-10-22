### users
`POST /api/users` - Creates a new user and returns the newly created user as current user in the sessions current user slice, along with their saved recipes

### session
`POST /api/session` - login user
`DELETE /api/session` - logout 

### recipes
`GET /api/recipes` - fetch all recipe data to display in index view
`GET /api/recipes/:recipe_id`  - fetch complete data for a single recipe including comments
`POST /api/recipes/:recipe_id/comments` - post new comment from current user for a recipe
`POST /api/recipes/:recipe_id/saves` - post a new recipe save for the current user
`POST /api/recipes/:recipe_id/ratings` - post a new rating for recipe from the current user
`POST /api/recipes/:recipe_id/marks` - post a new mark as cooked for the recipe for the current user

### comments
`DELETE /api/comments/:comment_id` - delete a comment
`POST /api/comments/:comment_id/likes` - post a new like from the current user for the comment

### comment_likes
`DELETE /api/likes/:like_id` - current user un-likes a comment

