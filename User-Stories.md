# `User Stories`

# Users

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
    * I can log out of my account and be redirected to the login page.
      * So that I can easily log out to keep my information secure.

# Posts/Images
## Post Post/Image
* As a user I want to be able to post images/gifs with a description, and I want to be able to share my experiences.

### Acceptance Criteria:
  * Users can click on the new post icon at the navigation bar to start creating a post.
  * After filling out the appropriate information, a user can click on the submit button to create the post.

## Read Post/Image
* As a logged in user I want to be able to see my own as well as other users' images/posts. I want to be able to see what moments and events that other users are sharing as well as other users can see what moments and events I am sharing.

### Acceptance Criteria:
* Users can go to to the home page upon login where they can view recent posts from the people they follow.
* Users can go to their own profile to view their own posts.
* Users can go to another user's profile to view their posts.

## Update Post/Image
* As a user I want to be able to edit my own Images/posts.

### Acceptance Criteria
* On their created post, users can click on a button that allows them to post to their profile page.
* After clicking the button, users will see a form where they can edit the description of their post.
* Users can submit their with the submit button after applying their changes.

## Delete Post/Image
* As a user I want to be able to delete Images/posts I have made in case I had accidentally posted the wrong image or just no longer want that post.

### Acceptance Criteria:
* On posts that a user creates, users can click on a button that allows them to delete the post.
* After clicking on the confirmation button, the post will be deleted from the application.

# Comments
## Create Comments
* As a logged in user, I would like to click on a photo and see an empty text area underneath it where I can type out my comment and submit it.

### Acceptance Criteria:
* On each post, users can click on the comment input below each post card to start their comment.
* After filling out the appropriate information, a user can click on the submit button to create the comment.

## Read Comments
* As a logged-in user, I would like to be able to view the comments that people leave on my posts and other users’ posts, so that I can see their reactions and opinions.

### Acceptance Criteria:
* Underneath a post/image in the feed, there is a section for comments, where I can read the comments left by other users.
* On an post’s details page, there is a section for comments, where I can read the comments left by other users.


## Delete comment(s) on a Post/Image
* As a logged in user, I would like to delete comments that I have posted.

### Acceptance Criteria:
* On the post where the comment is located, users can click on a button next to their comment that allows them to delete the post.
* After clicking on the confirmation button, the post will be deleted from the post.


# Likes (Coming Soon)
## Like Posts/Images
* As a logged in user, I want to like my favorite Posts/Images.

### Acceptance Criteria: 
* I can see a clickable hollowed icon that is viewable below a post/image in any list feed.
* When the icon is clicked, the post/image will be set as liked and the icon becomes filled.


## Unlike Posts/Images
* As a logged in user, I want to unlike my liked images.

### Acceptance Criteria:
* I can see a clickable filled icon that is viewable below an image in any list feed, if I have like that post/image.
* When I click the icon, the post's/image’s liked status is returned to default status, and the icon will become hollowed.


## View Liked Posts/Images
* As a logged in user, I want to view all of my liked posts/images.

### Acceptance Criteria:
* I can view all of my liked images from a favorites folder.
* The folder will display a list feed of all posts/images that I've liked and will be indicated with the filled in icon button.

## Logged Out User
* As a logged out user, I can see the opportunity to like favorite images, however I cannot like any images.

### Acceptance Criteria: 
* I can see an empty icon to click and like a  post/image. If I click the icon button I am prompted to the login/signup form/modal.


# Follows/Feed (Coming Soon)
## Follow
* As a registered user, I want to be able to follow other users.

### Acceptance Criteria: 
* On the user's page that logged in user wants to follow, the logged in user can click on a button to follow another user.
* The button will update from "Follow" to "Following."


## Unfollow
* As a registered user, I want to be able to unfollow other users.

### Acceptance Criteria:
* On the user's page that users want to follow, users can click on a button to unfollow another user.
* The button will update from "Following" to "Follow."


## Following Feed
* As a logged in user, I would like for my Following Feed to only consist of posts/images from people that I follow.
* As a non-logged in user, this feed would be inaccessible to me so I would to be prompted to sign-up or log-in.

### Acceptance Criteria: 
* Following Feed button should take me to a feed with recent photos from users that I follow.
* Following Feed button would pop up a modal asking to sign-up or log-in if I am not logged in.
