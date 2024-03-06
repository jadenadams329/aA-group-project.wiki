
## Restaurants:
  * Create Restaurant:
     * Method: POST
     * Path: `/restaurants`
     * Request Body (JSON):

            {
                "name": "Delicious Bites",
                "restaurant_type": "Italian",
                "logo" : "img.url",
                "address": "123 Main Street",
                "city": "Vista",
                "state": "California",
                "zip_code": 92081,
                "owner_id": 101
            }

     * Response Body (Successful Creation):

            {
                "id": 1,
                "name": "Delicious Bites",
                "restaurant_type": "Italian",
                "logo" : "img.url",
                "address": "123 Main Street",
                "city": "Vista",
                "state": "California",
                "zip_code": 92081,
                "owner_id": 101
            }

  * Get all Restaurants:
     * Method: GET
     * Path: `/restaurants`
     * Response Body (200 OK):

            [
                {
                    "id": 1,
                    "name": "Delicious Bites",
                    "restaurant_type": "Italian",
                    "logo" : "img.url",
                    "address": "123 Main Street",
                    "city": "Vista",
                    "state": "California",
                    "zip_code": 92081,
                    "owner_id": 101
                },
                {
                    "id": 2,
                    "name": "Tasty Grill",
                    "restaurant_type": "American",
                    "logo" : "img.url",
                    "address": "456 Elm Avenue",
                    "city": "Vista",
                    "state": "California",
                    "zip_code": 92083,
                    "owner_id": 102
                }
                // ... other restaurants
            ]

  * Get Restaurant by ID:
     * Method: GET
     * Path: `/restaurants/{id}`
     * Response Body (200 OK):

            {
                "id": 1,
                "name": "Delicious Bites",
                "restaurant_type": "Italian",
                "logo" : "img.url",
                "address": "123 Main Street",
                "city": "Vista",
                "state": "California",
                "zip_code": 92081,
                "owner_id": 101
            }
  * Update Restaurant:
     * Method: PUT
     * Path: `/restaurants/{id}`
     * Request Body (JSON):

            {
                "name": "Delicious Bites",
                "restaurant_type": "Italian",
                "logo" : "img.url",
                "address": "123 Main Street",
                "city": "Vista",
                "state": "California",
                "zip_code": 92081,
                "owner_id": 101
            }

     * Response Body (Successful Update):

            {
                "id": 1,
                "name": "Delicious Bites",
                "restaurant_type": "Italian",
                "logo" : "img.url",
                "address": "123 Main Street",
                "city": "Vista",
                "state": "California",
                "zip_code": 92081,
                "owner_id": 101
            }
  * Delete Restaurant:
     * Method: DELETE
     * Path: `/restaurants/{id}`
     * Response Body (Successful Deletion):

            {
               "message": "Successfully Deleted"
            }


## Reviews:
*  Create Review by restaurant id:
     * Method: POST
     * Path: `/restaurants/{restaurantId}/reviews`
     * Request Body (JSON):

            {
                "user_id": 101,
                "stars": 4,
                "review": "The food was excellent, and the service was top-notch!"
            }

     * Response Body (Successful Creation):

            {
                "id": 1,
                "name": "Delicious Bites",
                "restaurant_type": "Italian",
                "address": "123 Main Street",
                "city": "Vista",
                "state": "California",
                "zip_code": 92081,
                "owner_id": 101
            }
  *  Get all Reviews for a restaurant by restaurant id:
     * Method: GET
     * Path: `/restaurants/{restaurantId}/reviews`
     * Response Body (200 OK):

            [
               {
                  "id": 1,
                  "user_id": 101,
                  "restaurant_id": 42,
                  "stars": 4,
                  "review": "The food was excellent, and the service was top-notch!"
               },
               {
                  "id": 2,
                  "user_id": 102,
                  "restaurant_id": 42,
                  "stars": 5,
                  "review": "Absolutely loved the ambiance and flavors!"
               }
               // ... other reviews
            ]
  *  Get Review by id:
     * Method: GET
     * Path: `/reviews/{id}`
     * Response Body:

            {
               "id": 1,
               "user_id": 101,
               "restaurant_id": 42,
               "stars": 4,
               "review": "The food was excellent, and the service was top-notch!"
            }
  *  Update Review by Review id:
     * Method: PUT
     * Path: `/reviews/{id}`
     * Request Body:

            {
               "stars": 5,
               "review": "An unforgettable dining experience!"
            }
      * Response Body:

            {
               "id": 1,
               "user_id": 101,
               "restaurant_id": 42,
               "stars": 5,
               "review": "An unforgettable dining experience!"
            }
  *  Delete Review by Review id:
     * Method: DELETE
     * Path: `/reviews/{id}`
     * Response Body:

            {
               "message": "Successfully Deleted"
            }

## Menus:
  *  Create restaurant Menu by restaurant id:
     * Method: POST
     * Path: `/restaurants/{restaurantId}/menus`
     * Request Body:

            {
               "name": "Lunch Menu",
               "restaurant_id": 42
            }
     * Response Body:

            {
               "id": 1,
               "name": "Lunch Menu",
               "restaurant_id": 42
            }
  *  Get all Menu's for a restaurant by restaurant id:
     * Method: GET
     * Path: `/restaurants/{restaurantId}/menus`
     * Response Body (List of Menus with associated MenuItems):

            [
               {
                  "id": 1,
                  "name": "Lunch Menu",
                  "restaurant_id": 42,
                  "menu_items": [
                        {
                           "id": 101,
                           "name": "Burger",
                           "price": 10.99,
                           "photo_url": "https://example.com/burger.jpg"
                        },
                        {
                           "id": 102,
                           "name": "Salad",
                           "price": 8.49,
                           "photo_url": "https://example.com/salad.jpg"
                        }
                        // ... other menu items
                  ]
               },
               // ... other menus
            ]
  *  Get Menu by menu id:
     * Method: GET
     * Path: `/menus/{id}`
     * Response Body:

            {
               "id": 1,
               "name": "Lunch Menu",
               "restaurant_id": 42,
               "menu_items": [
                  {
                        "id": 101,
                        "name": "Burger",
                        "price": 10.99,
                        "photo_url": "https://example.com/burger.jpg"
                  },
                  {
                        "id": 102,
                        "name": "Salad",
                        "price": 8.49,
                        "photo_url": "https://example.com/salad.jpg"
                  }
                  // ... other menu items
               ]
            }
  *  Update Menu by menu id:
     * Method: PUT
     * Path: `/menus/{id}`
     * Request Body:

            {
               "name": "Dinner Menu"
            }
     * Response Body:

            {
               "id": 1,
               "name": "Dinner Menu",
               "restaurant_id": 42
            }
  *  Delete Menu by menu id:
     * Method: DELETE
     * Path: `/menus/{id}`
     * Response Body:

            {
               "message": "Successfully Deleted"
            }


## MenuItems:
  *  Create MenuItem by Menu id:
     * Method: POST
     * Path: `/menus/{menuId}/items`
     * Request Body:

            {
               "name": "Classic Burger",
               "price": 9.99,
               "description": "Juicy beef patty with all the fixings",
               "photo_url": "https://example.com/burger.jpg"
            }
     * Response Body:

            {
               "id": 1,
               "name": "Classic Burger",
               "price": 9.99,
               "description": "Juicy beef patty with all the fixings",
               "photo_url": "https://example.com/burger.jpg",
               "menu_id": 42
            }

  *  Get MenuItems for Menu by Menu id:
     * Method: GET
     * Path: `/menus/{menuId}/items`
     * Response Body:

            [
               {
                  "id": 1,
                  "name": "Classic Burger",
                  "price": 9.99,
                  "description": "Juicy beef patty with all the fixings",
                  "photo_url": "https://example.com/burger.jpg",
                  "menu_id": 42
               },
               {
                  "id": 2,
                  "name": "Veggie Wrap",
                  "price": 7.49,
                  "description": "Fresh vegetables wrapped in a whole-grain tortilla",
                  "photo_url": "https://example.com/veggie-wrap.jpg",
                  "menu_id": 42
               }
               // ... other menu items
            ]
  *  Get MenuItem by id:
     * Method: GET
     * Path: `/items/{id}`
     * Response Body:

            {
               "id": 1,
               "name": "Classic Burger",
               "price": 9.99,
               "description": "Juicy beef patty with all the fixings",
               "photo_url": "https://example.com/burger.jpg",
               "menu_id": 42
            }
  *  Update MenuItem by menu id:
     * Method: PUT
     * Path: `/items/{id}`
     * Request Body:

            {
               "name": "Deluxe Burger",
               "price": 11.99,
               "description": "Premium burger with gourmet toppings",
               "photo_url": "https://example.com/deluxe-burger.jpg"
            }
     * Response Body:

            {
               "id": 1,
               "name": "Deluxe Burger",
               "price": 11.99,
               "description": "Premium burger with gourmet toppings",
               "photo_url": "https://example.com/deluxe-burger.jpg",
               "menu_id": 42
            }
  *  Delete MenuItem by menu id:
     * Method: DELETE
     * Path: `/items/{id}`
     * Response Body:

            {
               "message": "Successfully Deleted"
            }


## Cart:
*  Create Cart:
     * Method: POST
     * Path: `/cart`
     * Request Body:

            {
               "user_id": 123,
               "restaurant_id": 42
            }
     * Response Body:

            {
               "id": 1,
               "user_id": 123,
               "restaurant_id": 42,
               "purchased": false,
               "created_at": "2024-03-05T10:00:00Z"
            }
  *  Get Cart by id:
     * Method: GET
     * Path: `/cart/{id}`
     * Response Body:

            {
               "id": 1,
               "user_id": 123,
               "restaurant_id": 42,
               "purchased": false,
               "created_at": "2024-03-05T10:00:00Z",
               "last_updated_at": "2024-03-05T11:30:00Z",
               "cart_items": [
                  {
                        "id": 101,
                        "cart_id": 1,
                        "menu_item_id": 5,
                        "quantity": 2
                  },
                  {
                        "id": 102,
                        "cart_id": 1,
                        "menu_item_id": 8,
                        "quantity": 1
                  }
                  // ... other cart items
               ]
            }
  *  Update Cart by id:
     * Method: PUT
     * Path: `/cart/{id}`
     * Request Body:

            {
               "purchased": true
            }
     * Response Body:

            {
               "id": 1,
               "user_id": 123,
               "restaurant_id": 42,
               "purchased": true,
               "created_at": "2024-03-05T10:00:00Z",
               "last_updated_at": "2024-03-05T12:15:00Z"
            }

  *  Delete Cart by id:
     * Method: DELETE
     * Path: `/cart/{id}`
     * Response Body:

            {
               "message": "Successfully Deleted"
            }


## CartItems:
  *  Create CartItem by Cart id:
     * Method: POST
     * Path: `/cart/{cartId}/cart-items`
     * Request Body:

            {
               "menu_item_id": 5,
               "quantity": 2
            }
     * Response Body:

            {
               "id": 101,
               "cart_id": 1,
               "menu_item_id": 5,
               "quantity": 2
            }
  *  Get CartItems by Cart id:
     * Method: GET
     * Path: `/cart/{cartId}/cart-items`
     * Response Body:

            [
               {
                  "id": 101,
                  "cart_id": 1,
                  "menu_item": {
                        "id": 5,
                        "name": "Classic Burger",
                        "price": 9.99,
                        "description": "Juicy beef patty with all the fixings",
                        "photo_url": "https://example.com/burger.jpg",
                        "menu_id": 42
                  },
                  "quantity": 2
               },
               {
                  "id": 102,
                  "cart_id": 1,
                  "menu_item": {
                        "id": 8,
                        "name": "Veggie Wrap",
                        "price": 7.49,
                        "description": "Fresh vegetables wrapped in a whole-grain tortilla",
                        "photo_url": "https://example.com/veggie-wrap.jpg",
                        "menu_id": 42
                  },
                  "quantity": 1
               }
               // ... other cart items
            ]
  *  Get CartItem by id:
     * Method: GET
     * Path: `/cart-items/{id}`
     * Response Body:

            {
               "id": 101,
               "cart_id": 1,
               "menu_item": {
                  "id": 5,
                  "name": "Classic Burger",
                  "price": 9.99,
                  "description": "Juicy beef patty with all the fixings",
                  "photo_url": "https://example.com/burger.jpg",
                  "menu_id": 42
               },
               "quantity": 2
            }
  *  Update CartItem by id:
     * Method: PUT
     * Path: `/cart-items/{id}`
     * Request Body:

            {
               "quantity": 3
            }

     * Response Body:

            {
               "id": 101,
               "cart_id": 1,
               "menu_item": {
                  "id": 5,
                  "name": "Classic Burger",
                  "price": 9.99,
                  "description": "Juicy beef patty with all the fixings",
                  "photo_url": "https://example.com/burger.jpg",
                  "menu_id": 42
               },
               "quantity": 3
            }
  *  Delete CartItem by id:
     * Method: DELETE
     * Path: `/cart-items/{id}`
     * Response Body:

            {
               "message": "Successfully Deleted"
            }
