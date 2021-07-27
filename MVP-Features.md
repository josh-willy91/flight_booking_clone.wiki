# Feature List

This project is a clone of the Robinhood app. This will have the main features of Robinhood.


## 1. User

* Users can sign up, log in, log out, and optionally delete their own account.
* Non-logged in users do not have accounts
* Users can use a demo log in to try the site.
* Users can't use certain features without logging in (buying or selling)

## 2. Dashboard + Portfolio

* C: All accounts have a dashboard/portfolio automatically created
* R: All stocks that are in the portfolio (plus details) and watchlist stocks are accessible
* U: This feature is a passive feature. Other features will update the information displayed.
* D: Dashboards and Portfolio will be deleted when the account is deleted

## 3. Asset/Stock Detail

* All users can access these pages, but cannot use the watchlist
* C: This stock is seeded from an API
* R: The API will give us the price history and we will display this data in a chart with different time intervals
* U: Every 15 minutes, we will do a API call to update the price and other company details
* D: N/A

## 4. Watchlist

* C: All accounts start with an empty Watchlist
* R: In the dashboard feature, the Watchlist will be displayed
* U: On the Asset/Stock Detail Page, there will be a button to add or remove this stock
* D: Watchlists will be deleted when the account is deleted

## 5. Asset/Stock Search

* All users can use stock acronyms or company name to search for a specific asset

## Reach/Bonus

* News
* Dark Mode
* Stock rating (buy, sell, hold)