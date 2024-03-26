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

* As an unregistered and unauthorized user, I would be able to visit the site as a guest without signing up or logging in, but I would easily find and clear button on `/login` pages to allow me to log in as a demo user.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the menu of account tag in navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a home page.


## R (Reading)

### Viewing portfolios/stocks

* As a logged in user, I want to be able to view my portfolio of invests.
  * When I'm on the `/` page:
    * I can view the total amount of my portfolio.
    * I can view the total amount of my portfolio changing with duration.
    * I can view my current holding stocks in a list and their prices changing with time period.

### Viewing Watchlists

* As a logged in user, I want to be able to view my watchlists of stocks.
  * When I'm on the `/` page:
    * I can view the watchlists of stocks created by myself.

* As a logged in user, I want to be able to view a specific watchlist and all stocks belong to this watchlist.
  * When I'm on the `/watchlists/:watchlistsId` page:
    * I can view the details of specific watchlists.

### Viewing Orders/Transactions

* As a logged in user, I want to be able to view the history of orders.
  * When I'm on the `/orders` page:
    * I can view the list of all orders.
  * When I'm on the `/users/current/history` page:
    * I can view the list of all orders.
  * When I'm on the `/stocks/:stockId` page:
    * I can view the list of all orders related to this stock.

* As a logged in user, I want to be able to view a specific orders in detail.
  * When I'm on the `/stocks/:stockId` page:
    * I can click each order to view the details.
  * When I'm on the `/users/current/history` page:
    * I can click each order to view the details.

### Searching Stocks

* As a logged in user, I would be able to search for stocks by entering the stock name or stock code inside search bar.
  * When I'm on any page of the site:
    * I can search stocks.

## C (Creating)

### Create a retirement plan as a new portfolio

* As a logged in user, I would be able to create my retirement plan as a new portfolio.
  * When I'm on the `/retirement` page::
    * I can click `Get started` button to create a new portfolio.

### Create a new watchlist

* As a logged in user, I would be able to create a new watchlist.
  * When I'm on the `/` page::
    * I can click `+` button on lists sidebar to create a new watchlist.

### Create a new order

* As a logged in user, I would be able to create a new watchlist.
  * When I'm on the `/` page::
    * I can click `+` button on lists sidebar to create a new watchlist.

### Add Stocks to portfolio by purchasing

* As a logged in user, I would be able to add new stocks by making an order purchase.
  * When the purchase order is complete:
    * I can see the stock is added into my portfolio.

### Add Stocks to watchlists

* As a logged in user, I would be able to add stocks into my watchlists.
  * When I'm on the `/stocks/:stockId` page:
    * I can click `Add to Lists` button to add current stock into watchlists.
  * When the purchase order is complete:
    * I can see the stock is added into my portfolio.

### Create Albums

* As a logged in user, I want to be able to create a new album.
  * When I'm on the `/albums/new` page:
    * I can create a new album.


### Updating Songs

* As a logged in user, I want to be able to update my songs by clicking an Update button.
  * When I'm on the `/users/current/songs` pages:
    * I can click "Update" to make changes to songs I have uploaded.


### Updating Albums
* As a logged in user, I want to be able to update my albums by clicking an Update button.
  * When I'm on the `/users/current/albums` pages:
    * I can click "Update" to make changes to albums I have created.
      * I can add or remove songs I uploaded from the albums.

### Deleting Songs

* As a logged in user, I want to be able to delete my songs by clicking a Delete button.
  * When I'm on the `/users/current/songs` pages:
    * I can click "Delete" to permanently delete a song I have uploaded.


### Deleting albums

* As a logged in user, I want to be able to delete my albums by clicking a Delete button.
  * When I'm on the `/users/current/albums` pages:
    * I can click "Delete" to permanently delete an album I have created.


### Viewing Likes

* As a logged in _or_ logged out user, I want to be able to view all the likes of the songs.
  * When I'm on the `/songs` or `/albums/:id` page:
    * I can view total likes of the songs.


### Editing Likes

* As a logged in user, I want to be able to like or unlike a song by clicking a heart button.
  * When I'm on the `/songs` or `/albums/:id` page:
    * I can like or unlike the songs.


### Playing Songs

* As a logged in user, I want to be able to play songs by clicking a play button.
  * When I'm on the `/songs` or `/albums/:id` page:
    * I can play the songs.


### Searching Songs

* As a logged in _or_ logged out user, I want to be able to search for songs by clicking the search button on the header.
  * When I'm on any page of the site:
    * I can click the search button for songs or albums searching.