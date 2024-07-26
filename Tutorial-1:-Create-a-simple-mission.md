![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/33ba5acd-a0fa-4623-b745-d51db388475e)

In this tutorial we'll create a simple mission where a tie fighter (controlled by the player) attacks the Millennium Falcon controlled by ai.

In this tutorial we will learn how to:
- Create a new mission
- Create a new campaign
- Create a new location
- Create a player ship
- Create an enemy ship
- Save our mission
- Optional: Add a thumbnail image to our campaign

### 1. Create a new campaign
A. In the mission editor open the _Add New Event_ Window. (Events -> Add New Event)  
  
![Image01](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/b10f35b5-e6a4-4735-9ba9-0a424c881e3f)  
  
B. In the window select the node _campaigninformation_ and then click _add node_  
  
![Image02](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/a9d3b88a-b3fd-4027-b8e2-9587ba3e60af)  
  
C. Type in the name of the _campaign_ the mission is a part of. The mission will appear under this campaign in the game's main menu when the mission is saved. For now, let's call the _campaign_ 'Mission Tutorials'.  
  
![Image03](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/ab1c45d0-967b-4f68-bd0e-e1a06461705f)  
You can add supplementary information about the campaign in the information box.  
  
**Note:** If you want more than one mission to appear under a campaign simply give the mission the same campaign name.  

### 2. Create a new location
A. In the _Add New Event_ window select the node _create location_ and then click _add node_.  
  
B. If the new node is overlapping the campaign node, you can click on it with the left mouse button and drag it to a new position  
  
![image04](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/b9709f12-f823-4f46-bd5f-c5c8954c11ef)  
![image05](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/f5c45d31-8185-4ce0-8cc4-285754856ecf)  
  
C. Type in the name of your new location (we'll call it 'Kessel') 
  
D. Change the _start here_ drop down box so that it says _true_. This tells the game that we want the player to start in this location. This is important for when a mission contains more than one location.  

### 3. Create a player ship
A. In the _Add New Event_ window select the node _preload_loadsingleship_. _Preload_ means that we want the game to load the ship before the mission starts, or before we enter a new location. 
  
B. Fill in the details as follows:  
- _Location:_ Kessel (tells the game that we want to load the ship in this location)  
- _isAI:_ false (we want the ship to be controlled by the player not AI)  
- _laser color:_ green (because Tie Fighters have green lasers)  
- _run once:_ true (this should always be set to true for the player ship)  
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/4785b9d2-b771-4038-952b-8a2ddf46bd17)
  
**Note:** Only one ship should have _isAI_ set to _false_. Otherwise the game becomes confused as to which ship is the player.  

### 4. Create an enemy ship
A. In the _Add New Event_ window select the same node again _preload_loadsingleship_. 
  
B. Fill in the details as follows:  
- _Location:_ Kessel (tells the game that we want to load the ship in the same location as the player craft)  
- _z:_ 5000 (we don't want the enemy ship to load on top of the player ship so move it 5000m on the z axis)  
- _type:_ yt1300 (that's the millennium falcon in case your wondering)  
- _name_: falcon (you can call it whatever you want really)  
- _allegiance:_ rebel (the opposite of our player craft, by default ai ships will attack enemy ships unless told not to)  
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/235949eb-176a-44cc-ab6e-07bb258c3957)
  
**Note:** The default radius of the mission area is 15000m, meaning you can input a location value between -15000 and 15000 for all three axis  

### 5. Save your mission
A. Click _file_ on the main menu and then _save as_ (file -> save as)  
  
![image08](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/4131e8ac-caad-478f-abd0-a4427e73d1ce)  
  
B. Type the name of the mission. We'll just call ours 'Test Mission' and then click _Save Mission As_.  
  
![image09](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/3140029e-c2c2-47b2-a5b7-2b52415c0542)  
  
C. Click _file_ on the main menu and then _Exit To Open Galaxy_  
  
![image09](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/61fb1335-1684-4f59-bce5-62ede8bc2139)  
  
D. Your campaign and mission should appear on the main screen ready to play. Have fun!  
  
![Image11](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/4657bc3d-f84d-40c0-a3bc-2e8d033cce35)  

### 5B. Optional: Make a thumbnail image for you campaign

A. Make an image for your thumbnail in whatever image editor you use, make the width resolution 1024 and the height resolution 512, and save it with the name of your campaign.

Note: The image file must match exactly the name of your campaign including upper and lower case letters.

B. In your file manager in Windows navigate to the following address: _C:\Users\YOURWINDOWSUSERNAME\AppData\LocalLow\OGTeam\Open Galaxy\Custom Missions_
   
D. Paste your file in the folder 

You can now run the game and your campaign should appear with your thumbnail  
  
![image](https://github.com/user-attachments/assets/548a03c5-e73e-46f2-9ebb-df447748e6a8)

