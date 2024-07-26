![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/919dce82-7b78-40d9-a5e1-9224b52d5a79)

In this tutorial we'll create a start and an end to the mission we made in the first tutorial.

In this tutorial we will learn how to
- Start an event series
- Add a mission briefing
- Optional: Add an audio file to the mission briefing
- Run a basic check to see if the enemy has been destroyed
- End the mission and return the game to the main menu

### 1. Start an event series

A. In the mission editor open the mission you made in the previous tutorial

B. Open the _Add Event Node_ window and select _starteventseries_ and then click add node.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/286a65b7-87fc-4c21-b173-76867634e1c9)

**Note:** You can start as many event series in a mission as you want but at the moment will just add one.

### 2. Add a mission briefing

A. Now in the _Add Event Node_ window scroll down and add the _displaymissionbriefing_ node

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/62db478b-cfad-436a-9d25-22e2d71b16e1)

**Note:** There are two conditions for an event to run, firstly if it matches the players current location (Kessel), and secondly, if the time designated has passed since the last node was run, i.e. if I have two event nodes, and the second node has a time value of 5, it will run five seconds after the previous node.

B. Set the time on the _displaymissionbriefing_ node to 0 because we want it to run before the mission starts

C. Set the location on the _displaymissionbriefing_ node to _kessel_ (which is our player's current location).

D. Add the text below to the _briefing_ (or you can write your own mission briefing)

> _A YT1300 transport has blasted its way out of Kessel Spaceport without clearance. The ship is suspected to be carrying spice. We need to set a strong example. If the ship doesn't stop, destroy it._

E. Now click on the connection circle on the start event series node and drag it to the connection circle on the display mission briefing node.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/09e6170e-91b3-4173-ae6c-196769698773)

You can now save your mission and play it. The mission will now start with the mission briefing you have created.

### 2B. Optional: Add an Audio File to your mission briefing

A. Go back to the _displaymissionbriefing_ node and fill in the following details.
> Audio File: Audio01  
> Internal File: false  

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/458fb6fa-7e0e-43e4-9477-7401d1752191)

B. In your file manager in Windows navigate to the following address: _C:\Users\YOURWINDOWSUSERNAME\AppData\LocalLow\OGTeam\Open Galaxy\Custom Missions_

<!-- markdownlint-disable-line --> C. Create a new folder with the name of your mission followed by '_audio' i.e. 'Tutorial Mission_audio'
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/f5d3d7d7-d966-4570-83d8-4d7089dc045d)
   
D. Add your audio file to the folder  

You can download a premade audio file here: https://file.io/GqrsW0vjEBF1
  
**NOTE:** Your audio file should be in .wav format and should have the same name that you wrote in the node, in this case 'Audio01'.

You can now save your mission and play it. The briefing will now play with audio.

### 3. Check to see whether the enemy ship has been destroyed and exit the mission if it has been destroyed

A. Now in the _Add Event Node_ window scroll down and select the _if ship is active_ node

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/c1f7fe69-12aa-4fca-a0c9-a029fce61f2b)

**Note:** This node checks whether the ship is active (i.e hasn't been destroyed) and returns true or false. You can use it check whether a ship has been destroyed or not. The node will also return false if the designated ship simply doesn't exist, has entered hyperspace, or simply been deactivated.

B. Connect the _displaymissionbriefing_ node to the _if ship is active_ node. This will cause the _ifshipisactivenode_ to run after the _displaymissionbriefing_ node.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/b5f1c0e4-ec31-4b34-8999-bcfd9b9bf22f)

C. Fill in the _location_ as 'Kessel' and write the name of the enemy ship in _name_, in this case 'falcon'

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/407d445f-04fe-4573-9d9f-7d80070e1108)

D. Now, if the ship has not been destroyed, we want to run the check again... and again until it has been destroyed...

So grab the connection circle marked _true_ and drag it back to the same node's input.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/7a70b266-5bd4-4de6-990a-3cbfc691b6e4)

E. We only want the game to run the check every few seconds (so as to not slow the game down) so in _time_ write _2_

This means that if the designated ship is active, it will run the node again every two seconds until the ship is not active (i.e. has been destroyed).

### 4. If the ship has been destroyed tell the game to exit the mission

A. Now in the _Add Event Node_ window scroll down and select the _exitmission_ node

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/3911c6cf-e382-48d7-9531-3e28bcd1e0a9)

B. Write in the _location_ as Kessel 

C. Connect the connection circle marked _false_ on the _ifshipisactive_ node and drag it to the _exitmission_ node

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/d313070f-8563-44f1-bf37-21fda33d2f7c)

D. Now we don't want to the game to exit the moment the enemy ship is destroyed... we want to give the player a few moments to enjoy their victory so write 10 in the _time_ section of the node. 

This means that the node will run 10 seconds after the previous node has run.

You can now save your mission and play it. After you destroy the enemy ship, the game should now exit to the main menu after 10 seconds.