# User Stories

## Users? / Session?

### Sign Up

* Starting as an unregistered and unauthorized user, the user would be able to sign up for a new account via a sign-up form.

    * When the user is on the `/signup` modal:
        * Sign-up form would require a unique e-mail, unique username, password, a first name, and last name.
        * Upon successfully filling in the sign-up form with valid data, the website will log you in.
    * If the user provides invalid inputs on the sign-up form:
        * The website would display errors on what validations were not passed and repopulate the prior information with the exception of the password field.

### Log In

* Starting as a registered and unauthorized user, the user would be able to log into a created account with the correct credentials by submitting a log-in form.
    
    * When the user is on the landing page:
        * If the user clicks on the Login button, a Log-in modal would populate two fields that are labelled as username and password
        * If the user provides the correct login credentials, the website would allow them access upon successful submission.
    * If the user provides invalid credentials on the log-up form:
        * The website would display errors on what validations were not passed and repopulate the prior information with the exception of the password field.

### Log Out

* Starting as a registered and authorized user, the user would be able to terminate their session by selecting a `logout` button located somewhere on the navbar.
    * Upon clicking on the button, the user is redirected to the landing page

### Demo Log In

* Starting as an unregistered and unauthorized user, the user would be able to log into a pre-made account easily by pressing a `Demo Login` button located somewhere on the landing page
    * Clicking this button will allow the user access into the website without having to login or signup.

# Portfolio

## The below user stories require a user to be registered and authorized.

Once logged in, the users experience will take place largely on this page. Please refer to the images accompanying the discriptions to know what areas of the website will display relevant information and their functionalities. For further details, use the `See More link or button` to access a modal with a more detailed view.

### Searchbar

* The user will be allowed to look up specific stocks by searching for the name of the stock.
    * If the user would like to see all stocks availiable, the user would search with a blank input
    * Once the user searches for a stock / all stocks, a modal will appear with the search results

### Getting Stock Detail
* The user would be able to select a stock from the Stock Exchange, Stocks Owned list, or the result from a search, and have the Stock Detail window populate relevant information.
    * The user would be able to change the amount of time displayed on the graph, which has the default value set to 3 months.

### Stock Exchange
* The Stock Exchange is a list of stocks that are available on the website. The list will be orgainized by stocks that have the largest growth in a user specified time period.
    * The user can click on the stock on the Exchange to have a modal appear and give a more detailed view into its growth history.

## User Details

### Watchlist
* The user is able to create and curate a list of stocks they would want to monitor closely in this window.
    * A user can create, delete, and update watchlists in this area.
        * Using the `+` or `-` button, the user can create or delete a watchlist.
            * Pressing the `-` button will cause a modal to pop up to confirm the user's decision.
        * A user can add and remove stocks from a created watchlist.
            * In the Stock Detail window, there is a `Add to Watchlist` button. A modal will appear that will allow the user to add this stock to a watchlist selected from a menu.
                * If a stock already exists on the selected watchlist, the `Submit` button will be toggled off
            * If the user wants to remove a stock from the watchlist, there is a `Remove` button located near the stock on the watchlist itself.


### Transactions
* The Stock Detail window will also have two buttons that render conditionally, being `Buy` and `Sell`. Pressing one of these will cause a modal pop-up to appear presenting a form to complete the transaction.
    * If the user provides invalid inputs, like attempting to sell more shares than they own, the modal would display errors on what validations were not passed.
    * If the user does not have inputs in a required field, the submit button is disabled.

### Transaction History

* This area of the window will display the current user's transaction history accross all their stocks.
    * If owner has more than 5 results in the window, a `See More` button will render that will create a modal to have all results returned

### Portfolio Value

* This area of the window will display the current user's total portfolio value and current buying power. 
    * The user will also be able to add, update, and delete their wallet and add funds to their buying power.

### Owned Stocks List

* The user will have a list view of the stocks they currently own. Selcting one of these stocks will populate the Stock Detail window with the relative information.
    * If owner has more than 5 results in window, a `See More` button will render that will create a modal to have all results returned
