# User-facing routes

## `/login`
### Log in page
This page displays a log in form
* GET /login
* POST /login

## `/sign-up`
### Sign Up Page
This page displays a signup form
* GET /signup
* POST /signup


## `/`
### Landing Page
This page displays when the user first accesses the website. This page will show a brief introduction of our application with access to log in and sign up features.
* GET /


## `/home`
### Home
This is the page that displays after a user is registered and authenticated. This page allows for users to see images and comments posted and created by user.
* GET /home
* GET /profile/:user_id


## `/profile/:user_id`
### Profile Page
* GET /