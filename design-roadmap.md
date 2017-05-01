# General

The characters will swap at the press of a button (Godot allows switching nodes, so this could be done through swapping out the texture of the player node with the texture of one the other characters).

An action button (control) is used to perform an action.  Depending on the puzzle, this could be done by using set_trigger(true), or to hide it until it's activated.
* A player animation will accompany the action (painting for the artist, using the laptop for the coder, or using a horn for the musician).

# Level 1

This is a tutorial level, so there are signs placed which will indicate that a character can use an action.  
* The first action is painting a platform with the artist. An animation needs to be created to show this action.
* The second action is switching to the coder, and a tutorial states how this is done.  
* Once the coder reaches the sign, another tutorial popup lets the player know they can use code to get through locked areas.  The coder uses a laptop to remove the barrier (CollisionShape2D) and activate the elevator.
* The elevator takes the coder down to the bottom of the building.  Another popup indicates that the player needs to swap to the musician.
* Once the musician reaches the bottom of the building, another popup explains that the musician can use the horn to activate fans.
* An animation blows the fan, and the elevator activates.
* The player takes the elevator down to the hallway that leads to the exit.