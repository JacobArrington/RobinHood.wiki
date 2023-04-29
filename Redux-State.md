# Example Redux State

```javascript
{
    "session": {
        1:{
            "id": 1,
            "username": "mommymoneybags",
            "email": "metal.chopstick@gmail.com",
            "first_name": "Belinda",
            "last_name" : "Powerbottom"
        }
    },
    "portfolio": {
        1:{
            "id": 1,
            "total_share_value": 10000,
            "wallet_id": [2, 5],
            "watchlist_id" :[3, 7],
            "owned_stocks_id": [1, 2, 3],
            "transaction_history": [3, 5 ,7, 12]
        }
    },
    "wallet": {
        2: {
            "id": 2,
            "cash": 15000,
            "account_num": 1234-1234-1234-1234,
            "routing_num":123456789
        },
        5: {
            "id": 5,
            "cash": 17,
            "account_num": 4321-4321-4321-4321,
            "routing_num": 987654321
        }
    },
    "watchlists":{
        3: {
            "id": 3,
            "name": "TECH LIST",
            "stock_id": [1, 2],
        },
        7:{
            "id": 7,
            "name": "HEALTH LIST",
            "stock_id": [3, 5],
        }
    },
    "shares": {
        1: /**APPLE STOCK ID IS 1**/ {
            "total_shares": 10
        },
        2: /**GOOGLE STOCK ID IS 2**/{
              "total_shares": 5
        },
        3: /**FACEBOOK STOCK ID IS 3**/{
              "total_shares": 15
        }
    },
    "transaction_history":{
        3:{
            "id": 3,
            "transaction_type": ("buy"),
            "total_shares": 15,
            "stock_id": 1,
            "ticker": "APPL",
            "price_per_share": 10.00
        },
        5: {
            "id": 5,
            "transaction_type": ("sell"),
            "total_shares": 5,
            "stock_id": 1,
            "ticker": "APPL",
            "price_per_share": 12.00
        },
        7: {
            "id": 7,
            "transaction_type": ("buy"),
            "total_shares": 5,
            "stock_id": 2,
            "ticker": "GGLE",
            "price_per_share": 8.00
        },
        12: {
            "id": 12,
            "transaction_type": ("buy"),
            "total_shares": 15,
            "stock_id": 3,
            "ticker": "FCBK",
            "price_per_share": 8.00
        },
    }
}
```
