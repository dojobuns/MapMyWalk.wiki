# **Backend Routes**

## HTML

* GET / StaticPagesController#Root

## API Endpoints

### **users**

* GET /api/users/:id - returns the information of the logged in user and to search for other users
* POST /api/users - sign up
* DELETE /api/users/:id - deletes account of logged in user

### **session**

* POST /api/session - log in
* DELETE /api/session - log out

### **walks**

* GET /api/users/:id/walks - returns all users specified walks
* GET /api/walks/:id - returns specific walk of wildcard
* POST /api/walks - creates a walk
* PATCH /api/walks/:id - edits the walk with specified wildcard
* DELETE /api/walks/:id - deletes the walk with specified wildcard

### **comments**

* GET /api/walks/:id/comments - returns all comments for walk with specified wildcard
* POST /api/comments - creates a comment
* PATCH /api/comments/:id - edits a comment
* DELETE /api/comments/:id - deletes a comment

### **cheers**

* POST /api/walks/:id/cheers - cheers for the walk
* DELETE /api/walks/:id/cheers - uncheers the walk

### **favorite_walks**

* GET /api/favorite_walks - returns all favorite walks of logged in user
* POST /api/walks/:id/favorite_walks - favorites a walk
* DELETE /api/walks/:id/favorite_walks - unfavorites a walk

### **friends**

* GET /api/friends - returns all logged in user's friends
* POST /api/friends/:id - friends a walker
* DELETE /api/friends/:id - unfriends a walker