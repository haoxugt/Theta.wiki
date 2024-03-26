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


## Portfolios/Stocks

### C: Create a retirement plan as a new portfolio

* As a logged in user, I would be able to create my retirement plan as a new portfolio.
  * When I'm on the `/retirement` page::
    * I can click `Get started` button to create a new portfolio.

### R: View portfolios/stocks

* As a logged in user, I want to be able to view my portfolio of invests.
  * When I'm on the `/` page:
    * I can view the total amount of my portfolio.
    * I can view the total amount of my portfolio changing with duration.
    * I can view my current holding stocks in a list and their prices changing with time period.

### U: Update portfolio

* Add Stocks to portfolio by purchasing

  * As a logged in user, I would be able to add new stocks by making an order purchase.
    * When the purchase order is complete:
      * I can see the stock is added into my portfolio.

* Delete Stocks from portfolio by selling

  * As a logged in user, I would be able to remove stocks by making a selling order.
    * When the selling order is complete:
      * I can see the stock is removed from my portfolio.

* Update stock shares from portfolio by selling

  * As a logged in user, I would be able to change stocks by making a new order.
    * When the order is complete:
      * I can see the stock shares are changed in my portfolio.

* Update portfolio information
    * As a logged in user, I would be able to change portfolio information when I am on the `/users/current/investing` page.
      * I can update information/cash of current portfolio, and maker transfer between two portfolios.

### D: Delete portfolio

* As a logged in user, I would be able to delete my retirement portfolio by clicking delete button.
  * When I'm on the /retirement pages:
    * If the current amount of portfolio is 0, I can click "delete" to delete this retirement plan.

## Watchlists

### C: Create a new watchlist

* As a logged in user, I would be able to create a new watchlist.
  * When I'm on the `/` page::
    * I can click `+` button on lists sidebar to create a new watchlist.

### R: View Watchlists

* As a logged in user, I want to be able to view my watchlists of stocks.
  * When I'm on the `/` page:
    * I can view the watchlists of stocks created by myself.

* As a logged in user, I want to be able to view a specific watchlist and all stocks belong to this watchlist.
  * When I'm on the `/watchlists/:watchlistsId` page:
    * I can view the details of specific watchlists.

### U: Update watchlists

  * As a logged in user, I would be able to add/remove stocks to/from watchlists.

    * As a logged in user, I would be able to add stocks into my watchlists.
      * When I'm on the `/stocks/:stockId` page:
        * I can click `Add to Lists` button to add current stock into watchlists.

    * As a logged in user, I would be able to remove stocks from my watchlists.
      * When I'm on the `/watchlists/:watchlistId` page:
        * I can click `x` button to delete the stock from my watchlist.

  * As a logged in user, I would be able to update information of watchlists.
     * When I'm on the `/` page:
       * I can click `...` button to choose to rename my watchlist.

### U: Delete watchlists
* As a logged in user, I would be able to add/remove stocks to/from watchlists, when I'm on the `/` page:.
  * I can click `...` button to choose to delete my watchlist.

## Orders

### Create a new order

* As a logged in user, I would be able to create a new order.
  * When I'm on the `/stock/:stockId` page::
    * I can enter the order information to create a new order.

### View Orders/Transactions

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


### Update Orders/Transactions (only for pending limit orders)

* As a logged in user, I would be able to update stocks when I'm on the `\orders\:orderId\edit` page:
  * I can update limit price and/or shares of stocks.

### Delete Orders/Transactions (only for pending limit orders)

* As a logged in user, I would be able to delete stocks when I'm on the `\orders\:orderId` page:
  * I can click `cancel` button to delete this order.


## Search

### Searching Stocks

* As a logged in user, I would be able to search for stocks by entering the stock name or stock code inside search bar.
  * When I'm on any page of the site:
    * I can search stocks.

### Viewing search results

* As a logged in user, I would be able to view search results.
  * When I'm on any page of the site:
    * I can view the search result and click the item to redirect to the stock page.










