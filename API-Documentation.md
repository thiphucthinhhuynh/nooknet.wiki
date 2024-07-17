# Stores
* View all Stores
  * `GET /api/stores`
* Get details of a Store from a Store id  
  * `GET /api/stores/:storeId`
* View the store owned by the Current User
  * `GET /api/stores/current`
* Create a Store
  * `POST /api/stores`
* Update a Store
  * `PUT /api/store/:storeId`
* Delete a Store
  * `DELETE /api/store/:storeId`

# Items 
* View all Items
  * `GET /api/items`
* Get details of an Item from an Item id 
  * `GET /api/items/:itemId`
* View all Items of a specific Store
  * `GET /api/stores/:storeId/items`
* Create an Item for a Store
  * `POST /api/stores/:storeId/items`
* Update an Item
  * `PUT /api/items/:itemId`
* Delete an Item
  * `DELETE /api/items/:itemId`

# Like
* View all Likes of an Item
  * `GET /api/items/:itemId/likes`
* User can like an Item
  * `POST /api/items/:itemId/likes` 
* User can unlike an Item
  * `DELETE /api/likes/:likeId`

# Follow
* User can view who follow them
  * `GET /api/follow/current-followers`
* User can view who they follow
  * `GET /api/follow/current-followees`
* User can follow another user
  * `POST /api/follow/:receiverId`
* User can unfollow another user
  * `DELETE /api/follow/:receiverId`

# Review
* View all Reviews of a Store
  * `GET /api/stores/:storeId/reviews`
* Create a Review for a Store
  * `POST /api/stores/:storeId/reviews`
* Update a Review
  * `PUT /api/reviews/:reviewId`
* Delete a Review
  * `DELETE /api/reviews/:reviewId`

# Search
* Get results of searching for Item or User by their name
  * `GET /api/search`


