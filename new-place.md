# Generate a new place
`newPlace(color, picture_name, place_name, portals, npcs, items)`

## Arguments:
### color
the background color
### picture_name
the name of the picture which is drawn at the place (file must be in the pictures folder)
### place_name
the name of the place which is shown at the top of the screen wPlace functionsPlace functionshen you are at the place
### portals
the table with the portals which are created from the `newPortal()` function
### npcs
the table with the npcs which are created from the `newNPC()` function
### items
the items table, which can be filled whith the `newItems,()` function

## Returns:
A new place

# Add a place to the world
`addPlace(place)`

## Arguments
### place
the place, created from the `newPlace()` function