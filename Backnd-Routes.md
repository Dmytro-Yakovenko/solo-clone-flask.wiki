# Authentication
*  A new user can sign up for an account. After successful registration, a session is established.
    * `POST /api/auth/signup`
* An existing user can log in to their account, establishing a session.
    * `POST /api/auth/login`
* A logged-in user can log out, ending the session.
    * `POST /api/auth/logout`

# Users
* A logged-in user can get a list of all users.
    * `GET /api/users`
* A logged-in user can view a user.
    * `GET /api/users/:id`

# Pins
* A logged-in user can create a new pin.
  * `POST /api/pins`
* A logged-in user can view current  pin.
  * `GET /api/pins/:id`
* A logged-in user can get a list of all their pins.
  * `GET /api/pins`
* A logged-in user can update their pins.
  * `PUT /api/pins/:id`
* A logged-in user can delete their pins.
  * `DELETE /api/pins/:id`


# Boards
* A logged-in user can create a new board.
  * `POST /api/boards`
* A logged-in user can view their board.
  * `GET /api/boards/:id`
* A logged-in user can get a list of all their boards.
  * `GET /api/boards`
* A logged-in user can update their board.
  * `PUT /api/boards/:id`
* A logged-in user can delete their board.
  * `DELETE /api/boards/:id`


# Comments
* A logged-in user can add a comment to any pin.
  * `POST /api/comments/:pint_id`
* A logged-in user can get a list of all pins.
  * `GET /api/comments/:pin_id`
* A logged-in user can update their comment.
  * `PUT /api/comments/:id`
* A logged-in user can delete their comment.
  * `DELETE /api/comments/:id`
