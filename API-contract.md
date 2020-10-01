## Routes for User Authentication and Authorization 
| Method | Route | Explanation |
|--|--|--|
| POST | /users | Registers a new user for AsyncAwait |
| POST | /users/tokens | Allows a registered user to login to AsyncAwait |
| GET | /users/tokens | Verifies that a users token is valid |

## Project Routes 
| Method | Route | Explanation |
|--|--|--|
| POST | /users/:userId/projects | Create a new project for a given user |
| PATCH | /users/:userId/projects/:projectId | Update a project |
| GET | /users/:userId/projects/:projectId | Get a specific project for a user |
| GET | /users/:userId/projects | Get all projects for a given user |
| DELETE | /users/:userId/projects/:projectId | Delete a given project for a user |

## Idea Routes
| Method | Route | Explanation |
|--|--|--|
| POST | /users/:userId/projects/:projectId/ideas | Create a new idea in a project |
| PATCH | /users/:userId/projects/:projectId/ideas/:ideaId | Update an idea |
| GET | /users/:userId/projects/:projectId/ideas | Get ideas for a project |
| GET | /users/:userId/projects/:projectId/ideas/:ideaId | Get an idea |
| DELETE | /users/:userId/projects/:projectId/ideas/:ideaId | Delete an idea |

