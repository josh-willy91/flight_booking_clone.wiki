# Frontend Routes
### Landing/Splash
  - 'GET/bookyou'

### Login
  - 'GET/bookyou/login'
  - 'POST/bookyou/login'

### Signup
  - 'GET/bookyou/signup'
  - 'POST/bookyou/signup'

### Home
  - 'GET/bookyou/home'

### Dashboard
  - 'GET/bookyou/:userId'
  - 'POST/bookyou/:userId'

------------------------------------------------------------------------------------------------------------------------------------------------------

# API Routes

    - Homepage
        - Any user can view a summary of this application, sign up, or log in.
            - `GET '/'`
    - Login Page
        - Any user can attempt to log in using the login form and if successful, be redirected to the user's dashboard. On failure, validation errors will appear on the page.
            - `GET '/login'`
    - Signup Page
        - Any user sign up via the sign up form that have strict validation rules.
            - `GET '/signup'`
    - Dashboard
      - A logged-in user may view his or her dashboard (portfolio and watchlist) and a search bar to search for a specific company
        - `GET /user/:id/dashboard`
        - `POST /user/:id/dashboard` (search bar)
    - Stock Details
      - A logged-in user may view a stock's detail page and perform these actions:
            - buy stock
            - sell stock
            - add/remove from watchlist
      - (Reach)
        - news
        - analyst ratings

        - `GET /company/:id`
        - `PUT /company/:id` (watchlist)

    -  Buy Page
        - A logged-in user edit purchase order and confirms buy:
        - `GET /company/:id/buy`
        - `PUT /company/:id/buy` (buy stock, redirected /company/:id)

    - Sell Page
        - A logged-in user edit purchase order and confirms sale:
        - `GET /company/:id/sell`
        - `PUT /company/:id/sell` (sell stock, redirected /company/:id)

    - Account
      - A logged-in user may view his or her account details and button to delete your account
        - `GET /user/:id/account`
        - `PUT /user/:id/account` (change username only)
        - `DELETE /user/:id/account` (delete account)