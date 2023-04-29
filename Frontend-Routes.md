# User Frontend Routes

## Landing Page

This page is where the user would start their experience. Here the user would be able to login with their credentials, signup for a new account, and access the Demo User login.

### `Login Modal`

This modal would display a log in form

* `GET /login`
* `POST /login`

### `Signup Modal`

This modal would display a sign up form

* `GET /signup`
* `POST /signup`

## Portfolio

Once logged in, the users experience will take place largely on this page.

### `/`

On this page, there will be a window displaying the details of a stock, a stock exchange, a watchlist, and user information.

* `GET /stocks`
* `GET /stocks/:id`
* `POST /stocks/:stock_id/watchlist`
* `GET /portfolio/transaction`
* `POST /stocks/:id/transaction`
* `GET /portfolio/watchlist`
* `GET /watchlist/:id`
* `POST /portfolio/watchlist`
* `PUT /watchlist/:id`
* `DELETE /watchlist/:id`
* `GET /portfolio/wallet`
* `POST /portfolio`
* `PUT /portfolio/wallet/:id`
* `DELETE /portfolio/wallet/:id`