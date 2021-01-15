# API End Points

`users`
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - deposit/increase funds (manually or through sold stocks), decrease funds (through purchased stocks) 

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`stocks`
* `GET /api/stocks/:symbol` - return stock by `:symbol`

`holdings`
* `GET /api/holdings` - retrieves all user's held stocks
* `POST /api/holdings/:symbol` - add stock to holdings
* `PATCH /api/holdings/:symbol` -  purchase additional or sell (a portion) of own stocks
* `DELETE /api/holdings/:symbol` - sell entire quantity of stock

`watchlist`
* `GET /api/watchlist` - retrieves all user's watched stocks (index)
* `POST /api/watchlist/:symbol` - add stock to watchlist
* `DELETE /api/watchlist/:symbol` - remove stock from watchlist




