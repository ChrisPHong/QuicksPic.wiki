## Splash Page
* A user that is not logged in will see the splash page.
  * `/`
  * Displays a sign-up/register button that will take them to the sign-up form to enter their username, email, hashed password
  * Displays a log-in button that will take them to the log-in form to enter their credentials.
  * Displays the purpose and functionality of the web application.

## Log-in Page
* A user that is not logged in will see the log-in page.
  * `/login`
  * Displays a form where credentials can be entered.
  * Displays a log-in button that will check the entered credentials.
  * Displays a sign-up button that will take users to the sign-up page to create an account if they do not have an account.
  * Displays error if log-in attempt fails.

## Sign-up Page
* A user that is not logged in will see the sign-in page.
  * `/login`
  * Displays a form where credentials can be entered.
  * Displays a sign-up button that will enter user's information to create an account.
  * Displays a log-in button that will take users to the log-in page.
  * Displays error or errors if sign-up attempt fails.

## Photos
* Get all of the photos of the people you follow
  * `/photos`
  * Displays all the user's follower's photos on the feed

* Create a new Photo
  * `/photos`
  * Displays a button on dashboard to create a new photo in their profile.

* Update a Photo
  * `/photo/:id`
  * Displays an edit button on the user's photo in order to update the photo's caption. 

* Delete a photo
  * `/photos/:id`
  * Displays a button on the user's photo to delete that photo.

* Gets a specific photo
  * `/photo/:id`
  * Displays the name of the specific photo with all of the comments and likes.
  * Displays an edit button associated with the photo to update the photo's information.
  * Displays a delete button associated with photo to delete it from the user's profile. 

## Portfolio
* Logged in Users will get the user's portfolio and their photos beneath the profile photo.
  * `/`
  * Displays user's photos.

## Comments
* Get all of the comments of the people you follow
  * `/comments`
  * Displays all the user's follower's photos on the feed

* Create a new comments
  * `/comments/`
  * Able to create a comment underneath the photo that you've selected

* Update a Comment
  * `/comments/:id`
  * Displays an edit button on the user's comment in order to update the comment's text. 

* Delete a comment
  * `/comments/:id`
  * Displays a button on the user's photo to delete that comment and will be able to delete when pressed.
