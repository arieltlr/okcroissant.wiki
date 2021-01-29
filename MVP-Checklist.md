# MVP List
###  PinandNeedle, a Pinterest clone, is a social media platform that allows users to search, save, and share URLs, represented by images. Saved URL/images are referred to as pins. Users can organize their pins into groups called boards, follow other users, and discover new content on the home feed of pins. 

1. Hosting on Heroku (1 day 1/19/21)
2. New account creation, login, and guest/demo login (2 days 1/21/21)
    - Users can create accounts, sign in, and logout
      - Usernames must be minimum of 5 characters
      - Password must be minimum of 8 characters and include numbers and letters
    - Guest / demo users have full access to all functionality without creating an account
3. Boards (1 day 1/22/21)
    - Boards are containers for a subset of pins
    - Boards can be saved, edited and deleted from the database (CRUD cycle)
    - Users must create a board to save pins onto
    - Board shows preview image of first 1-3 pins (if board has fewer than 3 images the board will show 0 (nothing saved yet), 1 or 2 images depending on number of pins)
4. Pins (2 days 1/24/21)
    - Pins are images which house a link
    - Pins can be saved, edited and deleted from the database (CRUD cycle)
      - Saving a pin:
        - user must select or create a board in order to save a pin
        - pin is saved with boardId, and the pin will appear on the specified board
    - Initial feed - essentially an index page for all pins in the database
      - Shows list of links represented by images in a grid layout
      - Image height varies, but widths are uniform
      - Links at the top of the page for home, user profile, and search bar
      - On hover users can see:
        - Shortened version of the destination link
        - Dropdown list of the users boards 
        - Button to save the pin
      - On click the pin takes up the whole screen
        - Shortened version of the destination link
        - Dropdown list of the users' boards 
        - Button to save the pin
        - Description of the pin
        - Option to follow the user who made the pin 
        - If user clicks the image again there is a redirect to the link housed by the pin
5. Follows (1 day 1/25/21)
    - Users can follow other users
    - When user A views the profile of user B, there is option to follow user B
    - Following increments by 1 every time user A follows another user
    - Num Following is a link that shows all users that user A follows
      - Each user that user A follows has option to "unfollow"
6. Profile (1 days 1/26/21)
    - User show page with: 
      - Shows user's name, their @username, and brief self provided description, limited to 140 characters 
      - Includes an optional profile picture which users can upload 
      - Edit profile option
        - A form that pre-loads user info and allow users to resubmit their profile information to the database 
    - User's boards shown below user info
    - Add new pin: 
      - User can import a pin directly by using a link
    - Profile page has  with two toggle options - 
      - Pins created by the user
      - Pins saved by the user
      - Pins saved by the user are organized into groups called boards 
7. Discover/Search (3 days 1/29/21)
    - Search bar at the top of the page
    - Search terms matched against pin/board descriptions and names
    - Discover allows infinite scroll
8. Production README (.5 days 1/29/21)
9. BONUS - Notifications
    - When user saves a pin, a notification pops up telling the user that the pin has been saved
    - User A notified if user B follows them
    - User A notified if user B pins (saves) their pin
10. BONUS - pins display video content instead of images
    - Pins can show video instead of image
11. BONUS - "More Like This". When user selects a pin, a carousel of pins shows below
    - this requires adding a `tag` column to the pin table that categorizes pins
    - pins with the same tag as the selected pin would be shown in this carousel