
***
["In music, harmonics are used on a string instruments and wind instruments as way of producing sound on the instrument"](https://en.wikipedia.org/wiki/Harmonic#:~:text=In%20music%2C%20harmonics%20are%20used,%22glassy%22%2C%20pure%20tone.) but for our purpose, Harmonics (a Reverb clone) is a way of producing a safe and protected environment for musicians to find the equipment they need or want to make the music they desire.
***

## MVP's

1. Hosting on Heroku (1/19/2021)

2. User Authentication
    + User can create an account
    + User can logIn/logOut
    + When user is logged in they can access their 'Shop', make a for sale post, edit for sale post, destroy for 
      sale post, alter their feed of main page, add for sale item to watch list
    + While user is logged out, they cannot make a purchase (guest account?), cannot add items to watch list, cannot make a for sale post, 
    + both will have access to recently viewed as well as filter searches

3. For sale posts
    + Create for sale post of any type of gear that includes:
        - the name of the item being sold along with 
        - pictures 
        - price 
        - description 
        - button to make an offer (if logged in) 
        - button to add to watch list (if logged in)
        - name of the seller
        - rating of the seller
        - button to message the seller 
    + Read, any user can see the for sale posts even if they are not logged in 
    + Update any component of the for sale post, except for the sellers name and reviews
    + Delete any for sale post
    + has a counter below offer/watch list button showing how many users have made an offer/ have that gear in their watch list

4. main feed 
    + this is the main display of all gear for sale on the website, can be filtered to show only types of gear the user is interested in 
    + specific filters such as but not limited to: 
        - categories 
        - brands 
        - year 
        - condition 
        - price 
        - seller location.

5. watching button/ watching list
    + this area is where for sale post the user is highly interested in go, on the for sale page there is a button that allows the user to save to this list. this list is separate from the main feed. 
    + from the watch list a user can (when logged in) 
        - see the listing (picture and link to listing in name)
        - remove from watch list
        - add to cart
        - make an offer
        - see if the price has dropped/increased/
        - see if listing has ended/sold

6. Users shop
    + only allowed to have own shop when logged in 
    + can view shops even when logged out
    + has a list of all gear the user is currently selling
    + has reviews from previous buys/sells
    + has a randomly generated or user selected shop name ex 'Jose's Gear Bazaar', 'Jims Gear Depot' etc...

7. Production README (2/2/2021)

## BONUS

8. Users Gear Collection
    + a list of all gear user owns, not all for sale
    + a way to display all gear, with ability to click a button to make it for sale
