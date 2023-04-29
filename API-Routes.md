# SESSION

## Sign Up

* Method: POST
* URL: /api/users

* Headers:
    * Content-Type: application/json

* Body:

    ```json
    {
      "firstname": "Belinda",
      "lastname": "Powerbottom",
      "email": "metal.chopstick@gmail.com",
      "username": "mommymoneybags",
      "password": "secret password",
    }
    ```

## Log In / Demo Log In

* Method: POST
* URL: /api/session

* Headers:
    * Content-Type: application/json

* Body:

    ```json
    {
      "email": "metal.chopstick@gmail.com",
      "password": "secret password"
    }
    ```

## Log Out

* Method: DELETE
* URL: /api/session
* Body: none

# STOCKS

## GET ALL STOCKS

* Require Authentication: true

* Method: GET
* URL: /api/stocks
* Body: none

## GET STOCK DETAIL

* Require Authentication: true

* Method: GET
* URL: /api/stocks/:id
* Body: none

## ADD STOCK TO WATCHLIST

* Require Authentication: true

* Method: POST
* URL: /api/stocks/:stock_id/watchlist
* Body:  
  ```json
    {
      "stock_id": 1,
      "name": "Apple",
      "ticker" : "APPL",
      "price" : 15.00
    }
    ```

# TRANSACTIONS

## RETURN ALL TRANSACTIONS

* Require Authentication: true

* Method: GET
* URL: /api/portfolio/transactions
* Body: none

## CREATE A TRANSACTION

* Require Authentication: true

* Method: POST
* URL: /api/stocks/:id/transactions
* Body: 
   ```json
    {
      "transaction_type": ("buy", "sell")
      "total_shares" : 5
    }
    ```

# WATCHLIST

## RETURN ALL WATCHLISTS

* Require Authentication: true

* Method: GET
* URL: /api/portfolio/watchlist
* Body: none

## RETURN A WATCHLIST BY ID

* Require Authentication: true

* Method: GET
* URL: /api/watchlist/:id
* Body: none

## CREATE A WATCHLIST

* Require Authentication: true

* Method: POST
* URL: /api/portfolio/watchlist
* Body:

  ```json
    {
      "watchlist_name" : "Tech",
      "watchlist_desc" : "Wishlist for tech stock"
    }
    ```

## UPDATE A WATCHLIST


* Require Authentication: true

* Method: PUT
* URL: /api/watchlist/:id
* Body: 
   ```json
    {
      "watchlist_name" : "SOCIAL MEDIA",
      "watchlist_desc" : "Wishlist for SOCIAL MEDIA stock"
    }
    ```

## DELETE A WATCHLIST

* Require Authentication: true

* Method: DELETE
* URL: /api/watchlist/:id
* Body: none

# PORTFOLIO

## GET ALL WALLETS BY PORTFOLIO ID

* Require Authtication: true
* Method: "GET"
* URL: /api/portfolio/wallet
* Body: none


## ADD A WALLET

* Require Authtication: true
* Method: "POST"
* URL: /api/portfolio
* Body:
  ```json
    {
      "payment_type" : ("CHECKING", "SAVINGS"),
      "bank_name" : "Wells Fargo",
      "account_num" : 1234-1234-1234-1234,
      "routing_num" : 123456789
    }
    ```

## DELETE A WALLET BY ID

* Require Authtication: true
* Method: "DELETE"
* URL: /api/portfolio/:wallet_id


## UPDATE A WALLET BY ID

* Require Authtication: true
* Method: "PUT"
* URL: /api/portfolio/:wallet_id
* Body:
  ```json
    {
      "payment_type" : ("CHECKING", "SAVINGS"),
      "bank_name" : "Wells Fargo",
      "account_num" : 1234-1234-1234-1234,
      "routing_num" : 123456789
    }
    ```
