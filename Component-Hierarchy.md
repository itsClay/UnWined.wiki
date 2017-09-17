# React Component Hierarchy

#### Functional Component Hierarchy
- Root
  - App
    - NavBar
    - MainPage

NavBar
-----
- NavBar
  - Components
    - SessionButtonsContainer + SessionButtons
      - State: Session

<b> Note: </b> Remaining Components rendered in MainPage

Session
-----
- SessionFormContainer + Session Form
  - Route: `/#/login` + `/#/signup`
  - State: errors.login

Wines
-----
- WineIndexContainer + WineIndex
  - Route: `/#/wines`
  - State: wines, users, reviews
  - Components
    - WineIndexItem
      - State: wines[:id], users[:id]

- WineShow
  - Route: `/#/wines/:id`
  - State: wines[:id], users[:id]

- WineFormContainer
  - Route: `/#/wines/new`
  - State: errors.wines

Profile
-----
- Profile / Feed
  - Route: `/`
  - State: users, reviews
