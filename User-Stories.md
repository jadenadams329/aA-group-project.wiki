## Landing page

As a non-logged-in user, I want to be directed to the landing page when I open the app or visit the website.
-  Upon accessing the app, I should see a clean and inviting landing page.
- The landing page prominently displays two main options:
  - “Log In”: This button allows me to log in if I already have an account.
  - “Sign Up”: This button directs me to the registration process if I’m a new user.
- There should be minimal distractions on the landing page to encourage users to choose between logging in or signing up.

## Sign Up/Log In

As a user, when I click the “Sign Up” button, I want to see the sign-up form with the correct fields and a submit button.
- The sign-up form includes fields for:
  - Username
  - Password
  - Email
  - Phone number
  - Address
  - Name
- If I leave any of the fields blank or submit returns any validation errors, the form returns an error stating the specific field is required/what error happened.
- After successful account creation, I want to be redirected to the restaurants page.

As a user, when I click the “Log In” button, I want to see the login form.
- The login form opens with two inputs for username/email and password, along with a “Log In” button.
- After entering my credentials and clicking the “Log In” button, if the submission fails, I receive an error message stating “Incorrect Credentials.”
- After successful login, I am redirected to the restaurants page, and the top right corner displays a profile button instead of “Log In” or “Log Out” 
  buttons.

## Logout
As a logged-in user, I want to log out of my profile by following these steps:
1. Click Profile Dropdown Button:
   * In the top right corner of the app, I see a profile dropdown button (represented by a user icon or profile picture).
   * When I click this button, a dropdown menu appears.
2. Select Logout:
   * From the dropdown menu, I choose the “Logout” option.
   * A confirmation prompt appears, asking if I want to log out.
3. Confirm Logout:
   * If I select “Yes” to confirm, I am logged out of my profile.
   * After logout, I am automatically redirected to the landing page.

## Profile

As a logged-in user, I want to see a user profile dropdown button in the top right corner of the app. The dropdown button should be clearly visible and labeled as an user icon or profile picture of the current user. 
When I click on the button, it should display a menu with options related to my profile.

As a logged-in user, I want to navigate to my user profile by clicking the profile dropdown button. Upon selecting “User Profile,” I should be taken to a new screen displaying my profile information.

As a logged-in user, I want to view my profile details after clicking the “User Profile” option. The user profile screen should display relevant information such as:
- My name, email address, and profile picture (if available).
- My saved delivery address.
- Any reviews I’ve submitted.
- There should be an option to edit my profile details if needed.

As a logged-in user, I want to be able to edit my profile information.
- From the user profile screen, there should be an “Edit Profile” button.
- When I click this button, I should be taken to a screen where I can modify my profile details.
- I can update information such as my name, email address, phone number, and profile picture.
- After making changes, there should be a “Save” button to confirm the updates.
- If I decide not to save the changes, I can click “Cancel” to revert to the previous profile state.

As a logged-in user, I want to receive feedback and notifications during the editing process.
- If I successfully save my profile changes, I should receive a notification confirming the update.
- If there are any errors (e.g., invalid email format), I should receive an error message indicating the issue.
- The app should provide clear feedback to guide me through the editing process.


As a logged-in user, I want the option to delete my account if needed.
- In the user profile screen, there should be a “Delete Account” button.
- When I click this button, a confirmation prompt should appear.
- The prompt should ask me to confirm my decision to delete the account.
- If I confirm, my account should be permanently deleted, and I should be logged out.
- If I cancel, the deletion process should be aborted, and I remain logged in.

## User Restaurants
As a Logged in user, I want to be able to see a list of food categories with logos under the navigation bar.

As a Logged in user, I want to be able to see all of the restaurants that I've created. (from the profile section directing to a specific page)

As a Logged in user, I want to be able to create restaurants so that my restaurant can sell its menu items.

As a Logged in user, I should see a create restaurant button at the top of page.(Nav Bar)
- Clicking the create restaurant button should direct me to a form to input name, full address, description, a picture/logo of the restaurant and a create restaurant button at the bottom of the form.
- When submitting the create restaurant form, if any of the fields were left blank the form will return an error stating the specific field is required

As a Logged in user, I want to be able to update restaurants I've created so I can keep them up to date. (from the profile section listed at my restaurants and will direct to a page listing the restaurants with update/delete button)
- Clicking the update restaurant button should direct me to form with prefilled restaurant's information. Revise name, full address, description, a picture/logo of the restaurant and an update restaurant button at the bottom of the form.

As a auth user, I want to be able to delete restaurants I've created so that I can make sure that restaurant isn't taking online orders anymore.
- Delete a restaurant should pops up a modal with a msg and two buttons for the user to confirm the deletion.

As a user, I want to be able to see a list of all restaurants so I can choose which restaurant to order from.
- The list of all restaurants should include the picture of the restaurant, name, and rating.

## Reviews
As a user, I want to view all reviews for a specific restaurant.
- The reviews listed should include a username, the review, and the date of the review.

As a logged in user, I want to be able to write a review for a specific restaurant.
- If a logged in user has never submit a review for a specific restaurant, the user should see a submit review button on the restaurant page.
- By clicking the submit review button, a modal should pops up with the name and logo of the restaurant, a text area, star ratings, and submit button to create the review.

As a logged in user, I want to be able to update a review I've written
- if a review on the review list belongs to the user, the user should see an update review button next to the review.
- By clicking the update review button, a modal should pops up with the name and logo of the restaurant, a previous review at the text area, star ratings, and update review button to update the review.

As a user, I want to be able to delete a review I've written. (from profile section???)
- Delete Review should pops up a modal with a msg to confirm the deletion and two buttons for the user to confirm.

## Menu
As a user, when I click on a restaurant I want to see the different categories of food in that restaurants menu.(ie sweets,seafood,chicken, ect)

 As a user when i place my cursor over all clickable items on the page the cursor changes to a pointer.

As a user, when looking at menu items I want to see:
*  a picture of the item
* a description of the item
* the price of the item
* a "plus" button to add that item to my cart

As a user, if I own a restaurant on each menu item I want to see:
*  a link to add an item to my menu
* a link on each item to remove it from the menu
   * if the remove link is pressed then a modal will pop up asking "Are you sure you would like to delete this item?" with "yes" and "cancel" buttons
     * if you press yes that item is deleted from the menu and is no longer seen
     * if you press cancel the restaurant menu is brought back without changes

    * if I click the link to add an item to my menu I want to see a form that has fields for:
    * name
    * description
    * price
    * add a picture
    * a create button
      * if create button is clicked the new item is created and i am redirected to the restaurants menu page

      *   When i click the create button and the creation is unsuccessful I receive an error indicating what fields of the form are missing or need to be changed.

As a user when I create a menu item I will be redirected to my restaurants page where I can see the new item on the menu.

As a user if I am the owner of a restaurant I want to see a link at the bottom of each menu item that says "delete" or "remove"
* when I select the delete or remove link I want to see a modal pop up asking im im sure I would like to remove *item name* from my menu with a yes and a cancel button.
  * if I select the cancel button the modal will close with no change to the menu
  * if I select yes I want to be redirected back to the restaurant page where I can see the menu item has been removed.



## Cart
As a user, I should see a cart button at the top of the page that displays "0 items" next to "cart" when there are no items in my cart.

As a user, when I add items to my cart the cart button at the top should show how may items are in the cart at that time.

As a user, when I click on the cart button I should see a drop down that lists:
* the name of the restaurant at the top of the drop down
  * if I click the name of the restaurant in the dropdown menu I am redirected to the restaurants menu page.
*  all the current items in my cart
    * each item will have a "+" or "-" button next to it.
      * when I press the "-" button or the down arrow button it will decrement the number of that item by 1.
      * if I only have 1 of an item then when i press the "-" it will remove the item from my cart
      * when I press the "+" button or the up arrow button it will increment the number of that item by 1.

* a textarea to place special instructions for the order
  * if i click the text area for special delivery instructions it opens a modal with a textarea to enter instructions in, underneath that is the statement "You may be charged for extras" and, a save button at the bottom of the modal
* a subtotal
* a "checkout" button
  * when I press the "checkout" button I am brought to a page that shows my entire cart , my delivery address, any delivery instructions,an estimated delivery time-frame, a place to input my payment information, a place to add a tip to my order, and my final total with a "place order" button.
* an "add items" button.
  * if I press the "add items" button the cart menu is minimized and I ca
n add more items from the restaurant.



As a user,I should see an indicator of how many of each item I have in my cart on the cart button.




As a user if I go to a different restaurants menu page and add an item from there and I have items already in my cart from another restaurant I receive a pop up with a prompt stating "You currently have items from another location in your cart, would you like to continue that order or start over with this location." and a "Continue Previous Order" button and a "Start New Order" button.
* if I press the continue previous order button I will be redirected back to the restaurant I was previously ordering from.
* if I press the start new order button all items previously in my cart are removed and the new item I added appears in my cart with the new restaurant.
