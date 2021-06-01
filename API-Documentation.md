# API-Routes
![Schema image](https://ibb.co/ChnT9fC)
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User
* `GET /users` - Return all users.
* `GET /users/:id` - Return user data for a single user.
* `POST /users` - Create a new user.
* `POST /users/login` - Log in the user.
* `POST /users/logout` - Logs out the user.
* `PATCH /users/` - Update a user.
* `DELETE /users/:id/` - Delete a user.

## Game
* `GET /games` - Return all games.
* `GET /games/:id` - Return game data for a single game.
* `POST /games` - Create a new game.
* `PATCH /games/:id/` - Update a game.
* `DELETE /games/:id/` - Delete a game.

## Team
* `GET /teams` - Return all teams.
* `GET /teams/:id` - Return team data for a single team.
* `POST /teams` - Create a new team.
* `PATCH /teams/:id/` - Update a team.
* `DELETE /teams/:id/` - Delete a team.

## GameJam
* `GET /gamejams` - Return all game jams.
* `GET /gamejams/:id` - Return game jam data for a single game jam.
* `POST /gamejams` - Create a new game jam.
* `PATCH /gamejams/:id/` - Update a game jam.
* `DELETE /gamejams/:id/` - Delete a game jam.

## Skill
* `GET /skills` - Return all skills
