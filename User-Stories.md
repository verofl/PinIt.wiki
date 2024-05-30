# Feature 1: Pins

## Create Pins
* As a logged in user, I can create a new pin
  * When I am on the `/feed`:
    * Choose the **Create** link on the top left of screen to be brought to a pin creation page
  * **Create** page `/new`  will include inputs for the title, description, and an image


## Read/View Pins
* As a viewer or logged in user, I can see a display of pins on the home and access the individual pin page
  * `/feed` will display all the pins

## Update Pins
* As a logged in user and the creator of the particular pin, I can update the pin
  * Hovering over an **OWNED** pin, I can choose the pencil icon to edit the pin
    * `:pinId/update` will allow me to update the specific pin

## Delete Pins
* As a logged in user and the creator of the particular pin, I can delete the pin
  * Hovering over an **OWNED** pin, I can choose the pencil icon to delete the pin
    * A Delete Confirmation Modal will ask the me again if I would like to delete the pin

----------------------------------------------------------------------------------------------------------------------------------------------


# Feature 2: Comments

## Create Comments
* As a logged in user, I can create a new comment
  * When I am on the `/:pinId`:
    * I can find the input box to the right of the pin's image to and create a comment
 

## Read/View Comments
* As a viewer or logged in user, I can see a display of comments on the individual pin page
  * I can view all the comments for that individual pin on the `/:pinId` page

## Update Comments
* As a logged in user and the creator of the particular comment, I can update the comment
  * I can edit my **OWN** comment, by clicking on the three dots below it (Choose Edit)
    * Choosing **EDIT** will expand the old comment and allow edits


## Delete Comments
* As a logged in user and the creator of the particular comment, I can update the comment
  * I can delete my **OWN** comment, by clicking on the three dots below it (Choose Delete)
    * Delete will automatically happen

----------------------------------------------------------------------------------------------------------------------------------------------

# Feature 3: Boards

## Create Boards
* As a logged in user, I can create a new board
  * I can also add/ remove Pins from the boards I have created

## Read/View Boards
* As a viewer or logged in user, I can see a display of boards on anyone's profile page `/:userId/boards`

## Update Boards
* As a logged in user and the creator of the particular board, I can update the board `/:userId/boards/:boardId/update`

## Delete Boards
* As a logged in user and the creator of the particular board, I can delete the board `/:userId/boards/:boardId`

----------------------------------------------------------------------------------------------------------------------------------------------


# Feature 4: Favorites


## Read/View Pins
* As a viewer or logged in user, I can see a display of my **favorited** pins `/:userId/favorites`

## Update Pins
* As a logged in user I can favorite pins `/:userId/favorites`

## Delete Pins
* As a logged in user I can unfavorite pins `/:userId/favorites`


----------------------------------------------------------------------------------------------------------------------------------------------


# Bonus Feature 1: Labels

## Create Labels
* As a logged in user, I can add labels to a pin `/:pinId/labels`

## Read/View Labels
* As a viewer or logged in user, I can see a display of labels on each of the pins `/:pinId`

## Update Labels
* As a logged in user and the creator of the particular pin, I can update its label(s) `/:pinId/labels/update`

## Delete Labels
* As a logged in user and the creator of the particular pin, I can delete its label(s) `/:pinId/labels`

----------------------------------------------------------------------------------------------------------------------------------------------


# Bonus Feature 2: Search

## Search Pins
* As a viewer or logged in user, I can search by label(s) for specific pins

## Read/View Pins
* As a viewer or logged in user, I can view the results of my search