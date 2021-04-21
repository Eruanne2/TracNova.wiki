# Frontend Routes

* `/`
  * `Splash`

* `/login` (`AuthRoute`)
  * `LoginForm`

* `/signup` (`AuthRoute`)
  * `SignupForm`

* `/dash` (`ProtectedRoute`)
  * `AppMenu` (has logout button and links to correlations page, variables page, and new entry form)
  * `NewEntryForm` (form to let the user add an entry. hidden at first, toggles visibility)
  * `VariablesIndex` (list all variables in a left sidebar, each link to their show page)
  * `CorrelationShow` (display user's first correlation)
  * buttons to go to correlations or variables page

* `/correlations/:id` (`ProtectedRoute`)
  * `AppMenu` (has logout button and links to correlations page, variables page, and new entry form)
  * `NewEntryForm` (form to let the user add an entry. hidden at first, toggles visibility)
  * `CorrelationsIndex` (list all correlations in a left sidebar, each link to their show page)
  * `CorrelationShow` (display selected correlation, default to the first)
  * `NewCorrelationForm` (hidden at first, toggles visibility with a '+' button)

* `/variables/:id` (`ProtectedRoute`)
  * `AppMenu` (has logout button and links to correlations page, variables page, and new entry form)
  * `NewEntryForm` (form to let the user add an entry. hidden at first, toggles visibility)
  * `VariablesIndex` (list all variables in a left sidebar, each link to their show pages
  * `VariableShow` (display selected variable, default to the first)
  * `NewVariableForm` (hidden at first, toggles visibility with a '+' button)

* `/dailylog` (`ProtectedRoute`)
  * `AppMenu` (has logout button and links to correlations page, variables page, and new entry form)
  * `VariablesIndex` (list all variables in a left sidebar, each link to their show page)
  * `NewEntryForm` (form to let the user add an entry)
