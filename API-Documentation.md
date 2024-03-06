
## Restaurants:
  * Create Restaurant:
     * Method: POST
     * Path: `/restaurants`
     * Request Body (JSON):

            {
                "name": "Delicious Bites",
                "restaurant_type": "Italian",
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
                "address": "123 Main Street",
                "city": "Vista",
                "state": "California",
                "zip_code": 92081,
                "owner_id": 101
            }
  * Update Restaurant:
     * Method: PUT
     * Path: `/restaurants/{id}`
  * Delete Restaurant:
     * Method: DELETE
     * Path: `/restaurants/{id}`

## Reviews:
*  Create Review by restaurant id:
     * Method: POST
     * Path: `/restaurants/{restaurantId}/reviews`
  *  Get all Reviews for a restaurant by restaurant id:
     * Method: GET
     * Path: `/restaurants/{restaurantId}/reviews`
     * Response Body (200 OK):

  *  Get Review by id:
     * Method: GET
     * Path: `/reviews/{id}`
  *  Update Review by Review id:
     * Method: PUT
     * Path: `/reviews/{id}`
  *  Delete Review by Review id:
     * Method: DELETE
     * Path: `/reviews/{id}`

## Menus:
  *  Create restaurant Menu by restaurant id:
     * Method: POST
     * Path: `/restaurants/{restaurantId}/menus`
  *  Get all Menu's for a restaurant by restaurant id:
     * Method: GET
     * Path: `/restaurants/{restaurantId}/menus`
  *  Get Menu by menu id:
     * Method: GET
     * Path: `/menus/{id}`
  *  Update Menu by menu id:
     * Method: PUT
     * Path: `/menus/{id}`
  *  Delete Menu by menu id:
     * Method: DELETE
     * Path: `/menus/{id}`


## MenuItems:
  *  Create MenuItem by Menu id:
     * Method: POST
     * Path: `/menus/{menuId}/items`
  *  Get MenuItems by Menu id:
     * Method: GET
     * Path: `/menus/{menuId}/items`
  *  Get MenuItem by id:
     * Method: GET
     * Path: `/items/{id}`
  *  Update MenuItem by menu id:
     * Method: PUT
     * Path: `/items/{id}`
  *  Delete MenuItem by menu id:
     * Method: DELETE
     * Path: `/items/{id}`


## Cart:
*  Create Cart:
     * Method: POST
     * Path: `/cart`
  *  Get Cart by id:
     * Method: GET
     * Path: `/cart/{id}`
  *  Update Cart by id:
     * Method: PUT
     * Path: `/cart/{id}`
  *  Delete CArt by id:
     * Method: DELETE
     * Path: `/cart/{id}`


## CartItems:
  *  Create CartItem by Cart id:
     * Method: POST
     * Path: `/cart/{cartId}/cart-items`
  *  Get CartItems by Cart id:
     * Method: GET
     * Path: `/cart/{cartId}/cart-items`
  *  Get CartItem by id:
     * Method: GET
     * Path: `/cart-items/{id}`
  *  Update CartItem by id:
     * Method: PUT
     * Path: `/cart-items/{id}`
  *  Delete CartItem by id:
     * Method: DELETE
     * Path: `/cart-items/{id}`
