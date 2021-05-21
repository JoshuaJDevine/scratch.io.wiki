# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Filter

* A logged in user may filter through games through specified filter options.

  * `POST/games/api`

## Rating

* A logged in user may add, edit, or delete a rating they have made to a game and see it update without having to refresh the page.

  * `POST /games/:id/`
  * `PUT /games/:id/`
  * `DELETE /games/:id/`

## Review

* A logged in user may add, edit, or delete a review they have made to a game and see it update without having to refresh the page.
  
  * `POST /games/:id/`
  * `PUT /games/:id/`
  * `DELETE /games/:id/`

## Adding a Custom Game Collection

* A logged in user may add a custom game collection in addition to the default collections.

  * `POST /mygames/libraries/add`
  * `DELETE /mygames/libraries/:libraryId/delete`

## Adding to Custom Game Collection

* A logged in user may add a game to their existing game collection, which by default includes All, Played, and Currently Playing, but with an option to create a custom game collection.

  * `POST /mygames/libraries/:libraryId/:gameId/add`
  * `PUT /mygames/:gameId/played`
  * `DELETE /mygames/libraries/:libraryId/:gameId/delete`
  * `DELETE /mygames/:gameId/delete`
