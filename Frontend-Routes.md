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
    * PostItem **(review 3)**
      * CommentIndex **(review 3)**
      * CommentForm **(review 3)**
  * WalkIndex
    * WalkIndexItem
  * UserDashboard
    * PostIndex

* `/walks`
  * WalkIndex
    * WalkIndexItem

* `/walks/new`
  * WalkForm

* `/walks/:walkId`
  * WalkShow

* `/walks/:walkId/edit`
  * WalkForm

* `/users/:userId/posts` **(review 3)**
  * PostIndex

* `/posts/new` (review 3)
  * PostForm

* `/users/:userId/posts/:postId/edit` **(review 3)**
  * PostForm

* `/users/:userId/posts/:postId/comments` **(review 3)**
  * CommentIndex

* `/users/:userId/posts/:postId/comments/new` **(review 3)**
  * CommentForm

* `/users/:userId/posts/:postId/comments/edit` **(review 3)**
  * CommentForm

* `/favorite_walks`
  * FavoriteWalksIndex

* `/friends`
  * FriendsIndex