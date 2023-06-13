Welcome to the IronReligion wiki!

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

# Workouts

### Workouts
* As a logged-in user, I want to be able to create a new workout routine.
  * When I'm on the workout routines page:
   * I can create and submit a new workout routine.
      * So that I can share my fitness plans and exercises with others.

### Viewing Workouts
* As a logged-in user, I want to be able to view a selection of the most recent workout routines.
   * When I'm on the workout routines page:
     * I can view the most recent workout routines and associated details.
       * So that I can explore and find inspiration from the workout routines shared by others.

### Updating Workouts
* As a logged in user, I want to be able to edit my workouts by clicking a menu button that displays an edit option on the associated workout anywhere that workout appears.
  * When I'm on the /workouts, or /users/:id/workouts pages:
    * I can click "Edit" to make permanent changes to workouts I've made.
      * So that I can fix any errors I make in my workouts.
### Deleting Workouts
* As a logged in user, I want to be able to delete my workouts by clicking a menu button that displays a delete option on the associated workout anywhere that workout appears.
  * When I'm on the /workouts, or /users/:id/workouts pages:
    * I can click "Delete" to permanently delete a post I've made.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

# Schedules
### Schedules
* As a logged-in user, I want to be able to book a class.
  * When I'm on the schedule page:
    * I can select a class from the available options and book a spot.
      * So that I can secure my attendance and participate in the desired class.
### Viewing Classes
* As a logged-in user, I want to be able to view the classes in the schedule.
  * When I'm on the schedule page:
    * I can see the list of classes with their respective details, such as date, time, and instructor.
      * So that I can plan my participation and choose the classes that suit my schedule and preferences.
### Delete Schedules
* As a logged-in user, I want to be able to delete a booking.
  * When I'm on the schedule page or my bookings page:
    * I can cancel my booking for a class that I had previously reserved.
      * So that I can free up my spot and allow others to attend in my place if needed.
# Carts
### Carts
* As a logged-in user, I want to be able to view all the products in my cart.
  * When I'm on the cart page:
    * I can see a list of all the products that I have added to my cart.
      * So that I can have an overview of the items I plan to purchase.
### Update Carts
* As a logged-in user, I want to be able to edit the products in my cart.
  * When I'm on the cart page:
    * I can make changes to the quantity or other attributes of the products in my cart.
      * So that I can adjust my purchase preferences before proceeding to checkout.

# Reviews
### Post Reviews
* As a logged-in user, I want to be able to post reviews on products.
  * When I'm on the product page:
    * I can write and submit a review for a specific product.
      * So that I can share my thoughts and feedback about the product with others.
### Viewing Reviews
* As a logged-in user, I want to be able to view reviews on products.
  * When I'm on the product page:
    * I can read and see the reviews and ratings provided by other users for that product.
      * So that I can gather insights and make informed decisions based on the experiences of others.
### Delete/Edit Reviews
* As a logged-in user, I want to be able to delete and edit my own reviews.
  * When I'm viewing a product page or my reviews page:
    * I can delete or make changes to the reviews I have previously submitted.
      * So that I can update my feedback or remove it if necessary.

# Comments

### Viewing Comments
* As a logged-in user, I want to be able to view comments on a specific workout or page.
  * When I'm on a /users/:id page,
    * I can see a list of comments related to that workout, including the comment author's name or profile picture and the content of the comment.
      * So that I can read and engage with the comments left by other users. 

### Adding Comments
* As a logged-in user, I want to be able to add comments to a post or page.
  * When I'm on /users/:id page,
    * I can click "Edit" to make permanent changes to comments I've made.
      * So that I can share my thoughts, opinions, or feedback on the workout.

### Editing Comments
* As a logged-in user, I want to be able to edit comments to a post or page.
  * When I'm on /users/:id page,
   * I can enter my comment in a comment input field and click a "Post Comment" button to submit my comment.
     * So that I can fix any errors I make in my comments details.


### Deleting Comments
* As a logged-in user, I want to be able to delete my own comments.
  * When I'm viewing /users/:id/ page and I have previously left a comment:
    * I can click on a "Delete" button next to my comment to remove it.
      * So that I can remove my comment if I change my mind or decide not to put a spell on someone anymore.