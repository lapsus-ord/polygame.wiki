## Homepage

- **GET** `/`<br>
Return the homepage with a form to create a room, list of user rooms and all public rooms

## Authentication

- **GET** `/auth/login`<br>
Return the login form ; needs a username and a password<br>
Only accessible to non-authenticated user

- **GET** `/auth/register`<br>
Return the register form ; needs a username and a password<br>
Only accessible to non-authenticated user

## Game room

- **GET** `/rooms/:code`<br>
Return a room page where a user can join and leave the room, a chatroom component, and a board where a user in the room can play<br>
Only an authenticated user can join and leave the room

## User profile

- **GET** `/users/me`<br>
Return the profile of the logged user

## Admin area

- **GET** `/admin`<br>
Return the admin area with three tabs where an admin can manage users, rooms and game models<br>
Only accessible to admin