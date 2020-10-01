Routes for User Authentication and Authorization 
POST /users
POST /users/tokens
GET /users/tokens

Project Routes
POST /users/:userId/projects
PATCH /users/:userId/projects/:projectId
GET /users/:userId/projects/:projectId
GET /users/:userId/projects
DELETE /users/:userId/projects/:projectId

Idea Routes
POST /users/:userId/projects/:projectId/ideas
PATCH /users/:userId/projects/:projectId/ideas/:ideaId
GET /users/:userId/projects/:projectId/ideas
GET /users/:userId/projects/:projectId/ideas/:ideaId
DELETE /users/:userId/projects/:projectId/ideas/:ideaId

