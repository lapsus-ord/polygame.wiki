# Backend HTTP API Routes

The HTTP API has a uri base of: `/api/v1`.

- [x] List of routes endpoints and a short description
- [ ] Documentation on error code and message,
- [ ] Documentation for request body

## Health

- **GET**	`/health`<br>
Health endpoint to see if the service is alive

## Authentication

- **POST**	`/auth/login`<br>
Login to an existing account

- **POST**	`/auth/register`<br>
Register a new account

- **GET**	`/auth/logout`<br>
Logout an authenticated account (remove refresh token from client cookies and the database)

- **GET**	`/auth/refresh`<br>
Has to be called to refresh the access and refresh token when it’s near it’s expiration time

## Users

- **GET**	`/users`<br>
Return all existing users<br>
Only accessible to admin (users with admin role)

- **GET**	`/users/:id`<br>
Return information about a specific user ; `:id` corresponds to the user's id<br>
Accessible to admin and the user who possesses this account

- **GET**	`/users/:id/rooms`<br>
Return rooms of a user ; `:id` corresponds to the user's id<br>
Accessible to admin and the user who owns this account

- **PATCH**	`/users/:id`<br>
Update user information ; `:id` corresponds to the user's id<br>
Accessible to admin and the user who owns this account

- **DELETE**	`/users/:id`<br>
Delete a user ; `:id` corresponds to the user's id<br>
Accessible to admin and the user who owns this account

## Rooms

- **GET**	`/rooms`<br>
Return all public rooms

- **GET**	`/rooms/all`<br>
Return all public and private rooms<br>
Only accessible to admin

- **POST**	`/rooms`<br>
Create a room and in the request body: the room’s name, the chosen game and if it’s public<br>
The user needs to be authenticated

- **GET**	`/rooms/:code`<br>
Return information about a room ; `:code` corresponds to the room’s code

- **DELETE**	`/rooms/:code`<br>
Delete a room ; `:code` corresponds to the room’s code<br>
Accessible to admin and the user who owns this room

- **GET**	`/rooms/:code/join`<br>
A user joins a room, and it returns a status message ; `:code` corresponds to the room’s code<br>
The user needs to be authenticated and don’t be part of the room

- **GET** `/rooms/:code/leave`<br>
A user leaves a room, and it returns a status message ; `:code` corresponds to the room’s code<br>
The user needs to be authenticated and be part of the room

## GameDefinitions (Game models)

- **GET**	`/games/definitions`<br>
Return all enabled game models

- **GET**	`/games/definitions/all`<br>
Return all game models with more information<br>
Only accessible to admin

- **POST**	`/games/definitions`<br>
Create a new game model<br>
Only accessible to admin

- **PATCH**	`/games/definitions/:slug`<br>
Update a game model ; `:slug` corresponds to the game model’s slug<br>
Only accessible to admin

- **PATCH**	`/games/definitions/:slug/switch`<br>
Update the “enabled” state of a game model ; `:slug` corresponds to the game model’s slug<br>
The game model needs to be implemented in code to be enabled<br>
Only accessible to admin

- **DELETE**	`/games/definitions/:slug`<br>
Delete a game model ; `:slug` corresponds to the game model’s slug<br>
Only accessible to admin