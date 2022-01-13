

## Users
A user that is not logged in can log in, or sign up. A logged in user may log out.
* POST /api/sesssion
* POST /api/users
* DELETE /api/session

## Pastries

A logged in user may create a pastry, update, or delete those pastries created by that user. A logged in user can see all created pastries.
* POST /api/entries
* PUT /api/entries/:id
* DELETE /api/entries/:id
* GET /api/entries