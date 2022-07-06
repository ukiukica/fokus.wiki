## Authentication

**Sign Up**
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
     * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.
       * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass.

**Log in**
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass.

**Demo User**
* As an unregistered and unauthorized user, I would like a visible button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

**Sign Out**
* As a logged-in user, I want to log out via the logout button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

****

## Camera Posts
* As a logged-in user or a guest, I should be able to see the list of all cameras in the database.
  * When I click on a camera post, a page should open with the associated camera specs, photos, quantity, and reviews.
* As a logged-in user, I should be able to create a camera post with the list of specifications, the price, and the quantity of the camera.
  * When I click the *Add a Camera* button, a modal appears to input camera information.
    * When I click the *Upload Photos* button, I should be able to select which photos I like to assign to the post.

****

## Reviews
* As a logged-in user or a guest, I should be able to view reviews associated with a camera post.
* Additionally, as a logged-in user I should be able to create, edit, and delete reviews.
  * When I click on a camera post, I should be able to view existing reviews as well as a review text box to add a review.
    * As the user who made the comment there should be *Edit* and *Delete* buttons available to me.
      * So that I can make changes to reviews I've made or remove them if I no longer want my reviews visible. 

****

## Search
* As a logged-in user or a guest, I should be able to search the cameras in the database
  * I should be able to click on the search result which takes me to the associated camera post.

****

## Checkout
* As a logged-in user, I should be able to click on the *Add to Cart* button on a camera post which adds the corresponding camera to my cart.
  * I should be able to remove the camera from my cart.
  * I should be able to complete the purchase by pressing the *Checkout* button.
    * After clicking the *Checkout* button, the cart should empty out.

****

## Purchase History
* As a logged-in user, I should be able to see the list of cameras I purchased.

****

## Wishlist
* As a logged-in user, I should be able to click on the *Add to Wishlist* button on a camera post which adds the corresponding camera to my wishlist.
  * I should be able to remove the items from my wishlist.