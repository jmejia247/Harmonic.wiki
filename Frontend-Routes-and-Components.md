# `HMTL/`

# `user/`
    `GET /api/users` - should retrieve all users for sale posts
    `POST /api/users` - sign up

# `session/`
    `POST /api/session` - logs user in
    `DELETE /api/session` - logs user out

# `sale_post/`
    `GET /api/sale_post` - all users for sale posts
    `GET /api/sale_post/:id` - specific sale post
    `POST /api/sale_post` - create a new sale post
    `POST /api/sale_post/cart/:id` - adds item to cart
    `POST /api/sale_post/watchlist/:id` - adds item to watchlist
    `PATCH /api/sale_post/:id` - edit a sale post 
    `DELETE /api/sale_post/:id` - delete a sale post 

# `mainfeed/`
    `GET /api/mainfeed` -  should display all for sale posts
    
# `watchlist/`
    `GET /api/watchlist` - displays all gear user has flagged to watchlist 
    `GET /api/watchlist/:id` - takes user to the selected gears sale post #might be a nested route
    `DELETE /api/watchlist/:id` - removes gear from watchlist

# `offers/`
    `GET /api/offers` - gets all the users offers
    `GET /api/offers/:id` - gets a specific offer
    `POST /api/offers` - creates an offer #might have to be nested in a sale post
    `DELETE /api/offers/:id` - deletes an offer

# `messages/`
    `GET /api/messages` - gets all the users messages
    `GET /api/messages/:id` - gets a specific message
    `POST /api/messages` - creates a message 
    `DELETE /api/messages/:id` - deletes a message

# `reviews/`
    `GET /api/reviews` - gets all users reviews
    `GET /api/reviews/:id` - gets a specific review
    `POST /api/reviews` - creates a review

# `cart/`
    `GET /api/cart` - gets users cart 
    `DELETE /api/cart/:id` - removes item from cart