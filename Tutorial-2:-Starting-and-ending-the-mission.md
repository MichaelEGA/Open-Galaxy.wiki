In this tutorial we'll create a start and an end to the mission we made in the first tutorial.

In this mission we will learn how to
- Start an event series
- Add a mission briefing
- Run a basic check to see if the enemy has been destroyed
- End the mission and return the game to the main menu

### 1. Start an event series

A. In the mission editor open the mission you made in the previous tutorial

B. Open the _Add Event Node_ window and select _start event series_ and then click add node.

**Note:** You can start as many event series in a mission as you want but at the moment will just add one.

### 2. Add a mission briefing

A. Now in the _Add Event Node_ window scroll down and add the _display mission briefing_ node

**Note:** There are two conditions for an event to run, firstly it matches the players current location (Kessel), and secondly, the time designated has passed since the last node was run, i.e. if I have two event nodes, and the second node has a time value of 5, it will run five seconds after the previous node.

B. Set the time on the _display mission briefing_ node to 0 because we want it to run before the mission starts

C. Set the location on the _display mission briefing_ node to _kessel_ (which is our player's current location).

D. Add the text below to the _briefing_ (or you can write your own mission briefing)

A YT1300 transport has blasted its way out of Kessel Spaceport without clearance. The ship is suspected to be carrying spice. We need to set a strong example. If the ship doesn't stop, destroy it.

E. Now click on the connection circle on the start event series node and drag it to the connection circle on the display mission briefing node.

You can now save your mission and play it. The mission will now start with the mission briefing you have created.

### 3. Check to see whether the enemy ship has been destroyed and exit the mission if it has been destroyed

A. Now in the _Add Event Node_ window scroll down and select the _if ship is active_ node

**Note:** This node checks whether the ship is active (i.e hasn't been destroyed) and returns true or false. You can use it check whether a ship has been destroyed or not. The node will also return false if the designated ship simply doesn't exist, has entered hyperspace, or simply been deactivated.

B. Connect the _display mission briefing_ node to the _if ship is active_ node. This will cause the _if ship is active node_ to run after the _display mission briefing_ node.

C. Fill in the _location_ as 'Kessel' and write the name of the enemy ship in _name_, in this case 'falcon'

D. Now, if the ship has not been destroyed, we want to run the check again... and again until it has been destroyed...

So grab the connection circle marked _true_ and drag it back to the same node's input.

E. We only want the game to run the check every few seconds (so as to not slow the game down) so in time write _2_

This means that if the designated ship is active, it will run the node again every two seconds until the ship is not active (i.e. has been destroyed).

### 4. If the ship has been destroyed tell the game to exit the mission

A. Now in the _Add Event Node_ window scroll down and select the _exit mission_ node

B. Write in the _location_ as Kessel 

C. Connect the connection circle marked _false_ on the _if ship is active_ node and drag it to the _exit mission_ node

D. Now we don't want to the game to exit the moment the enemy ship is destroyed... we want to give the player a few moments to enjoy their victory so write 10 in the _time_ section of the node. 

This means that the node will run 10 seconds after the previous node has run.

You can now save your mission and play it. After you destroy the enemy ship, the game should now exit to the main menu after 10 seconds.