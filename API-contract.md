Routes for User Authentication and Authorization 
| Method | Route | Explanation |
|--|--|--|
| POST | /users | Registers a new user for AsyncAwait |
| POST | /users/tokens | Allows a registered user to login to AsyncAwait |
| GET | /users/tokens | |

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

