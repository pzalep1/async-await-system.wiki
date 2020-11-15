## Routes for User Authentication and Authorization 
| Method | Route | Explanation |
|--|--|--|
| POST | /users | Registers a new user for AsyncAwait |
| POST | /users/tokens | Allows a registered user to login to AsyncAwait |
| GET | /users/tokens | Verifies that a users token is valid |
| PATCH | /users/:userId | Updates a user object |
| DELETE | /users/:userId | Deletes a user |

## Project Routes 
| Method | Route | Explanation |
|--|--|--|
| POST | /users/:userId/projects | Create a new project for a given user |
| PATCH | /users/:userId/projects/:projectId | Update a project |
| GET | /users/:userId/projects/:projectId | Get a specific project for a user |
| GET | /users/:userId/projects | Get all projects for a given user |
| DELETE | /users/:userId/projects/:projectId | Delete a given project for a user |
| POST | /users/:userId/projects/:projectId/users | Will add a user to a project |

## Idea Routes
| Method | Route | Explanation |
|--|--|--|
| POST | /users/:userId/projects/:projectId/ideas | Create a new idea in a project |
| PATCH | /users/:userId/projects/:projectId/ideas/:ideaId | Update an idea |
| GET | /users/:userId/projects/:projectId/ideas | Get ideas for a project |
| GET | /users/:userId/projects/:projectId/ideas/:ideaId | Get an idea |
| DELETE | /users/:userId/projects/:projectId/ideas/:ideaId | Delete an idea |
| POST | /users/:userId/projects/:projectId/ideas/:ideaId/status | Changes status of the idea |

## Comment Routes
| Method | Route | Explanation |
|--|--|--|
| POST | /users/:userId/projects/:projectId/ideas/:ideaId/comments | Create a new comment |
| PATCH | /users/:userId/projects/:projectId/ideas/:ideaId/comments/:commentId | Update a comment |
| GET | /users/:userId/projects/:projectId/ideas/:ideaId/comments | Get all of the comments for an idea |
| GET | /users/:userId/projects/:projectId/ideas/:ideaId/comments/:commentId | Get a comment |
| DELETE | /users/:userId/projects/:projectId/ideas/:ideaId/comments/:commentId | Delete a comment |

## Vote Routes
| Method | Route | Explanation |
|--|--|--|
| POST | /users/:userId/projects/:projectId/ideas/votes/:voteId | Add a vote |
| DELETE | /users/:userId/projects/:projectId/ideas/:ideaId/votes/:voteId | Delete a vote |
| PATCH | /users/:userId/projects/:projectId/ideas/:ideaId/votes/:voteId | Update a vote |
| GET | /users/:userId/projects/:projectId/ideas/:ideaId/votes | Gets all votes for an Idea |



