# Frontend Routes

My component are organized as follows:

* `Root`
   * `App`
      * `NavBar`
         * `SearchComponent` (Displayed depending on !!session)
      * (main component will be rendered here)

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

