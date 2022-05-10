# User Stories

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
    * I can log out of my account and be redirected to the login page.
      * So that I can easily log out to keep my information secure.

# Posts/Images
## Post Image/Post
* As a user I want to be able to post images/post/gifs, and I want to be able to share my experiences.
### Acceptance Criteria
  * There will be a button on the nav bar so when I click it, it will bring me to the form component that will have the necessary inputs for me to create a post.
  * In the modal/component there will be a button for me to submit my post with an image and description.
  * The inputs for images and the description will be required, if they are left empty error messages will appear above the form.
  * To exit out of the form page without submitting there will be a home button for me to exit out of the form modal/component, or you can click out of the modal.

### Add Funds

* As a logged in user, I want to be able to add funds to my wallet.
    * I can specify a dollar amount and deposit funds.
      * So that I can have money to buy stocks

### Viewing Wallet Balance

* As a logged in user, I want to be able to view my available wallet balance.
    * I can see my current available balance in my wallet.
      * So that I can see how much available funds I have.

### add funds or withdraw funds from wallet

* As a logged in user, I want to be able to edit my Wallet balance by clicking a manage balance button.
    * I can click "Manage Balance" to deposit or withdraw funds from my wallet.
      * So that I can cash out my earnings or add more funds to buy stocks

### Cash out available balance

* As a logged in user, I want to be able to cash out my wallet by clicking a ‘Cash Out’ button.
    * I can click "Cash Out" to immediately cash out my available balance.
      * So that I can buy lambos with my earnings.

## Asset

### create order/buy stocks

* As a logged in user, I want to be able to buy stocks..
    * I can specify a number of shares to purchase for a given stock as long as I have enough available funds.
      * So that I can buy stocks and become rich.

### Viewing owned assets

* As a logged in user, I want to be able to view my owned assets in my portfolio.
    * I can see a list of my owned assets.
      * selecting an asset will bring up the asset detail page with information on the stock.

### Update owned assets

* As a logged in user, I want to be able to buy more of a single stock or sell a portion of my owned shares. 
    * I can purchase more shares with my available balance or sell a portion of my owned shares.
      * So that I can liquidate my position in certain stocks, or purchase more.

### Cash out entire balance of an owned asset

* As a logged in user, I want to be able to cash out my position in a single stock by clicking a ‘Cash Out’ button.
    * I can click "Cash Out" to immediately cash out the total value of a single asset owned to my available balance.
      * So that I can minimize my losses or cash out my earnings.

## Live Dashboard

### View live dashboard

* As a logged in user, I want to be able to view a live dashboard of available stocks.
    * I can view a live graph of my portfolio balance, as well as a list of assets.
      * So that I can monitor my portfolio and view other assets easily in one place.


## Search

### make a search

* As a logged in user, I want to be able to search for specific assets and quickly sort through a list of results.
    * I can enter a search term in the search bar that will return results of stocks matching the term.
      * So that I can easily find stocks to purchase or watch.

## WatchList

### view watchlist

* As a logged in user, I want to be able to see my own watchlist
    * I can see assets on my watchlist and click them to bring up their detail page.
      * So that I can monitor stocks I am interested in.

### add asset to watchlist

* As a logged in user, I want to be able to add an asset to my watchlist
    * I can add an asset to my watchlist from the asset detail page.
      * So that I can monitor stocks I am interested in.

### remove asset from watchlist

* As a logged in user, I want to be able remove an asset from my watchlist
    * I can remove an asset from my watchlist.
      * So that I can stop monitoring an asset.