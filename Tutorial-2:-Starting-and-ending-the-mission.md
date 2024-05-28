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

A. Now in the _Add Event Node_ window scroll down and add select the _display mission briefing_

**Note:** There are two conditions for an event to run, firstly it matches the players current location (Kessel), and secondly, the time designated has passed since the last node was run, i.e. if I have two event nodes, and the second node has a time value of 5, it will run five seconds after the previous node.

B. Set the time on the _display mission briefing_ node to 0 because we want it to run before the mission starts

C. Set the location on the _display mission briefing_ node to _kessel_ (which is our player's current location).

D. Add the text below to the _briefing_ (or you can write your own mission briefing)

A YT1300 transport has blasted its way out of Kessel Spaceport without clearance. The ship is suspected to be carrying spice. We need to set a strong example. If the ship doesn't stop, destroy it.

E. Now click on the connection circle on the start event series node and drag it to the connection circle on the display mission briefing node.

You can now save your mission and play it. The mission will now start with the mission briefing you have created.

### 3. Check to see whether the enemy ship has been destroyed

