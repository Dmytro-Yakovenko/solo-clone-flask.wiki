### About Foodterest (as logged out user) `/`

**Top Navigation Bar** =>
* Foodterest logo and title (most left)
  * click redirects to About SplitSmart page
* Log in button and Sign up button (most right)
  * Log in - click redirects to Login page
  * Sign up - click redirects to Signup page

**Main Content** =>
* Title
  * Get your next cooking idea.
* images
  * images with food under the title.
* Organize expenses
  * Split expenses with any group: trips, housemates, friends, and family.
* Add expenses easily
  * Quickly add expenses on the go before you forget who paid.
* Pay friends back
  * Settle up with a friend and record any cash or online payment.

### Login `/login`

**Top Navigation Bar** =>
* Foodterest logo and title (most left)
  * click redirects to `/` page
* Log in button and Sign up button (most right)
  * Log in - click redirects to Login page
  * Sign up - click redirects to Signup page

**Login Form** =>
* Email address
* Password
* Log in button - click redirects to `/` page
* Demo user button - click redirects to `/` page

### Signup `/signup`

**Foodterest Logo** =>
* click redirects to `/` page

**Signup Form** =>
* First Name
* Last name
* Email address
* username
* Image URL
* Password
* Sign me up! button - click redirects to `/pins` page

### On Every Page (as logged in user)

**Top Navigation Bar** =>
* Foodterest logo and title (most left)
  * click redirects to `/pins` page
* Profile button and collapsible dropdown menu (most right)
  * Hello, {name}!
  * Logout - click redirects to `/pins` page

###  `/pins`

**Main Content Header** =>
* Subheader
  * all boards related to the user
  * click redirects to `/boards/:id` page
* Pins (page with all pins)
* Every pin has Save button with Modal Window which saves in on specific board
* Add a pin button(`+`) - click opens Add Pin page
* Pins list (list of all pins)
  * click redirects to individual Pin page (`/pins/:id`)

 

### `/pins/:id`


**Main Content** =>
This page displays: 
  * Pins details with its  title, author, description, time, ingredients and comments
  * An update and delete button if it belongs to the currently logged in user.
  * click redirects to `/boards/:id` page
  * Logged in users can add pins to a board and also leave(create), update(edit), remove a comment on this page.

  * Add a pin button(`+`) - click opens Add Pin page

### Create comment modal
  * Comment - prefilled(textarea)
  * Cancel button - click closes modal
  * Post button



### Edit Comment modal


* Edit comment

**Edit Comment Form** =>
* Comment - prefilled(text area)
* Cancel button - click closes modal
* Save button - click closes modal



### Delete Comment modal



* Are you sure you want to delete this comment?
* Cancel button - click closes modal
* DELETE button - click closes modal and deletes comment







### Boards `/boards/:id`

**Main Content** =>


This page displays:


*  navigation bar with  add pin Button ('+'), login/signup or logout button.
* each board has all pins related to specific board









