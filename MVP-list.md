
***
["In music, harmonics are used on a string instruments and wind instruments as way of producing sound on the instrument"](https://en.wikipedia.org/wiki/Harmonic#:~:text=In%20music%2C%20harmonics%20are%20used,%22glassy%22%2C%20pure%20tone.) but for our purpose, Harmonics (a Reverb clone) is a way of producing a safe and protected environment for musicians to find the equipment they need or want to make the music they desire.
***

## MVP's

1. Hosting on Heroku (1/19/2021)

2. User Authentication
    + User can create an account
    + User can logIn/logOut
    + When user is logged in they can navigate the site more free, make a review, edit their review, destroy their 
        review, alter search results, add listing to cart
    + While user is logged out, can search for gear and add listings to cart

3. listings
    + Read, any user can see the for sale posts even if they are not logged in
    + has a counter below offer/watch list button showing how many users have that item in cart
    + can leave a review of that type of gear

4. reviews
    + users(logged in and out) can see product reviews
    + users(logged in) can make a review for a product
    + users (logged in and on their own reviews) can edit or delete a review
    + on top of reviews is a tab that indicate how many reviews there are

5. search
    + users can search for gear based on filters, such as: 
      + guitar
      + bass
      + drums
      + keyboards
      + brands
        + model
      + price
      + title

6. cart
    + both logged in and out users can add items to their cart
    + if cart is empty has link to categories search
    + when items are in cart, there is a header that indicates how many unique items are in the cart
    + user can remove any item from cart
    + on homepage there is a shopping cart icon that has a drop down of all items in cart as well as a button to cart

7. Production README (2/2/2021)

## BONUS

8. watching button/ watching list
    + this area is where for sale post the user is highly interested in go, on the for sale page there is a button that allows the user to save to this list. this list is separate from the main feed. 
    + from the watch list a user can (when logged in) 
        - see the listing (picture and link to listing in name)
        - remove from watch list
        - add to cart
        - make an offer
        - see if the price has dropped/increased/
        - see if listing has ended/sold

9. Users shop
    + only allowed to have own shop when logged in 
    + can view shops even when logged out
    + has a list of all gear the user is currently selling
    + has reviews from previous buys/sells
    + has a randomly generated or user selected shop name ex 'Jose's Gear Bazaar', 'Jims Gear Depot' etc...

10. main feed 
    + this is the main display of all gear for sale on the website, can be filtered to show only types of gear the user is interested in 
    + specific filters such as but not limited to: 
        - categories 
        - brands 
        - year 
        - condition 
        - price 
        - seller location.

11. Users Gear Collection
    + a list of all gear user owns, not all for sale
    + a way to display all gear, with ability to click a button to make it for sale
