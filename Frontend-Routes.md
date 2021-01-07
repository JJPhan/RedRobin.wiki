# Frontend Routes

My component are organized as follows:

* `Root`
   * `App`
      * `NavBar`
            * `SearchComponent`
      * (main component will be rendered here)
      * `Footer`

* `/` (If logged off)
   * `Splash`

* `/` (If logged in) 
   * `DashBoardComponent`
      * `GraphComponent`   
      * `DepositComponent`
      * `SideWindowComponent`
         * `PortfolioComponent`
         * `WatchlistComponent`
   * NewsfeedComponent`

* `/login` & `/signup`
   * `SessionForm`

* `/stocks/:stockSymbol` 
   * `GraphComponent`
   * `CompanyInfoComponent`
   * `OrderComponent`
   * `SideWindowComponent` 
      * `PortfolioComponent`
      * `WatchlistComponent`
   * `NewsfeedComponent`

