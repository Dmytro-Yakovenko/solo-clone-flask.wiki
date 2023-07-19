## Users stories

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a signup form
  * When I'm on the `/signup` page:
    * I would like to be able to enter my first name, last name, username, image_url, email address, and preferred password on a clearly laid out form
    * I would like the website to log me in upon successful completion of the signup form
  * When I enter invalid data on the signup form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my entries

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a login form
  * When I'm on the `/login` page:
    * I would like to be able to enter my usermame and password on a clearly laid out form
    * I would like the website to log me in upon successful completion of the login form
  * When I enter invalid data on the login form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user

### Log Out

* As a logged in user, I want to log out via an easy to find log out button inside the profile button's dropdown menu
  * When I'm on any page:
    * I can log out of my account and be redirected to the About Page for Foodterest

## Pins

### Creating Pins

* As a logged in user, I want to be able to add new pins via an easy to find button inside the Navigation Bar and on all pages on right side
  * When I'm on any page (excluding the `/signup` or `/login` pages):
    * I can click "Add/create a pin" to view an Add Pin page with a clearly laid out form
    * I can enter an title, ingridienst, time and description of a new pin
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Viewing Pins

* As a logged in user, I want to be able to view a list of Pins on home page

* As a logged in user, I want to be able to view an individual Pins
  * When I'm on the `/pins/:id` page:
    * I can view a current pin

### Deleting Pins

* As a logged in user, I want to be able to remove my pin by clicking a button.
  * When I'm on the `/pins/:id` page:
    * I can click "Remove this pin" to redirect me to the my pins page

* As a logged in user, I want to be able to update my pins on the Edit Pin page
  * When I'm on the `/pins/:id/edit` page:
    * I can click "Delete pin" 

## Boards

### Creating Boards

* As a logged in user, I want to be able to add new boards
  * When I'm on the all pages:
    * I can click "Add a a board" to view an Add Board page with a clearly laid out form
    * I can enter the title  and description 
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Viewing Boards

* As a logged in user, I want to be able to view all of my boards
  * When I'm on the `/boards` page:
    * I can view all boards created by myself

* As a logged in user, I want to be able to view specific board  on Board Page
  * When I'm on the `/boards/:id` page:
    * I can view all pins for specific board
    

### Updating Expenses

* As a logged in user, I want to be able to update the description and title of specific board
  * When I'm on the `/boards/:id` page:
    * I can click  on "Edit board", and view an Edit Board page with a clearly laid out form
    * I can change the description and/or amount
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and reset the form to the original data

### Deleting Boards

* As a logged in user, I want to be able to delete a board by clicking a button that appears on each board listing
  * When I'm on the  `/boards/:id` pages:
    * I can click the red DELETE button to permanently delete a board


## Comments

### Creating Comments

* As a logged in user, I want to be able to add comments to a pin
  * When I'm on  `/pin/:id` page:
    * I can click on a pin to enter my comment and click "Post" button
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and clear the form

### Viewing Comments

* As a logged in user, I want to be able to view comments of a pin
  * When I'm on the `/pins/:id` pages:
    * I can click on a pin to view all of its comments

### Updating Comments

* As a logged in user, I want to be able to edit my comments of a pin
  * When I'm on the `/pins/:id` page:
    * I can click on a pin to view all of its comments and click the gray pencil button to open an Edit Comment page with a clearly laid out form
    * I can change the comment
  * When I enter invalid data on the form:
    * I would like the website to inform me of the validations I failed to pass, and reset the form to the original data

### Deleting Comments

* As a logged in user, I want to be able to delete my comments of a pin
  * When I'm on the  `/pins/:id` page:
    * I can click on a pin to view all of its comments and click the red X button to permanently delete a comment
