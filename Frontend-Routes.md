# **Frontend Routes**

### **Components**
* Root
  * App
    * NavBar
    * Main Component
    * Footer

### **Routes**

The following routes will render the components on the page in the main component and any corresponding nested components.

* `/`
  * Splash

* `login`
  * SessionForm

* `signup`
  * SessionForm

* `/home`
  * ProfileComponent

* `/users/:userId`
  * ProfileComponent
  * WalkIndex
    * WalkIndexItem
  * UserDashboard
    * WalkIndex

* `/walks`
  * WalkIndex
    * WalkIndexItem

* `/walks/new`
  * WalkForm

* `/walks/:walkId`
  * WalkShow

* `/walks/:walkId/edit`
  * WalkForm

* `/walks/:walkId/comments`
  * CommentIndex

* `/walks/:walkId/comments/new`
  * CommentForm

* `/walks/:walkId/comments/edit`
  * CommentForm

* `/favorite_walks`
  * FavoriteWalksIndex

* `/friends`
  * FriendsIndex