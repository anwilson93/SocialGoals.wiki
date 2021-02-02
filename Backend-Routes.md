# API Routes

***


## Users
*  **_POST /api/users_** - sign up
***


## Session
***

*  **_POST /api/users_** - log in
*  **_GET /api/users_** - restore user
*  **_DELETE /api/users_** - log out


## Goals
***

*  **GET /api/goals** - returns relevant goals (filtered by data/params)
*  **GET /api/goals/:id** - returns goals
*  **POST /api/goals** - creates a goal
*  **PATCH /api/goals/:id** - edit a goal
*  **DELETE /api/goals/:id** - remove a goal


## Diary Entries
***

*  **GET /api/entries** - returns relevant entries (filtered by data/params)
*  **GET /api/entries/:id** - returns entries
*  **POST /api/entries** - creates a entries
*  **PATCH /api/entries/:id** - edit a entries
*  **DELETE /api/entries/:id** - remove a entries


## Follows
***

* POST /api/follow - follow a user or goal
* DELETE /api/follow - unfollow a user or goal


## Likes
***

* POST /api/likes - like a diary entry or goal
* DELETE /api/likes - unlike a diary entry or goal


## Comments
***

* **GET /api/comments/goal/:goalId** - return all the comments on goal
* **GET /api/comments/entry/:entryId** - return all the comments on a diary entry
* **POST /api/comments/goal/:goalId** - comment on a goal
* **POST /api/comments/entry/:goalId** - comment on a entry
* **DELETE /api/comments/goal/:goalId** - delete a comment on a goal
* **DELETE /api/comments/entry/:goalId** - delete a comment on a diary entry

