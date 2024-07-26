![image](https://github.com/user-attachments/assets/5b2831c1-da34-4c1e-9193-9d50cf1baa94)

Below is a list of all the available node functions in the mission editor.

### Add AI Tag to Large Ship      
    
This node adds an AI Tag (command) to a large ship. It does not work with small ships.   
    
**Extra Information**     
- If your not sure if a ship is a largeship or smallship check the wiki. /n   
- The following tags are added to the largeship when first loaded: 'nospeed', 'fireweapons', 'norotation'.     
- A large ship is any ship that cannot be controlled by the player i.e.  bulk freighters, corvettes, and stardestroyers are large ships but the tie fighter, x-wing, millenium falcon, and shuttles are not.     
- This function will affect any ship whose name contains the designated string.   

### Add AI Tag to Small Ship      
    
This node adds an AI Tag (command) to a small ship. It does not work with large ships.   
    
**Extra Information**     
- If your not sure if a ship is a smallship or largeship check the wiki. /n   
- The following tags are added to the smallship when first loaded: 'threequarterspeed', 'singlelaser', 'lowaccuracy', 'chasewithdraw', 'resetenergylevels', 'targetallprefsmall'.     
- A small ship is any ship that can (theoretically) be controlled by the player i.e. the tie fighter, x-wing, millenium falcon, and shuttles are small ships but the bulk freighters, corvettes, and stardestroyers are not.     
- This function will affect any ship whose name contains the designated string.   

### Activate Hyperspace      
    
This node causes a ship or ships to jump to hyperspace   
    
**Extra Information**     
- When activated the ship will jump out of the scene and be deactivated.     
- This node should only be used on non-player ships     
- For making the player jump to hyperspace use the 'change location' node.     
- If you want the ship to 'return' you will need to load a new ship with the same name and parameters.     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.   

### Activate Docking      
    
This node causes the designated ship to dock with the target ship   
    
**Extra Information**     
- This function will affect the first ship whose name contains the designated string.     
- Rotation speed is the speed with which the ship rotates into position.     
- Movement speed is the speed with which the ship moves into position.     
- When docking the while will always rotate BEFORE it moves into position     
- When disengaging from docking only there is not rotation and the rotation speed value is not used.   

### Campaign Information  
  
This is used to define the campaign information that will appear in the menu before the mission is loaded.  

**Extra Information**
- The mission will be included in a list of missions which share the same campaign name.  
- This missions will be organised by their file names alphabetically and numerically.  
- This node does not need to be linked to any others. OG will automatically search for and run this node when making the game's menu.  
- The campaign information should be the same for each mission, or there should be one mission with the information and the rest should says 'none' or blank.  
- The image file is the image associated with the campaign. Make sure that this is either the same for all missions, or there is one mission with the file name and the rest say 'none' or a left blank. The image should be in the same folder as the custom mission files.  

### Change Location      
    
This node unloads the current location and loads a new one while simulating a hyperspace jump   
    
**Extra Information**     
- You can only jump to locations you have created in the mission using the 'create location' node. The game will abort changing location if it can't the location.      
- If the location is left as 'none' the node will run regardless of location.   

### Custom Node  
  
Use this node to access a custom mission function that has no node.

### Create Location      
  
This creates a new location in the mission. At least one location is needed.
    
**Extra Information**     
- If the location is not found (or you leave the location as *none*) OG will load a random location     
- Look for a list of all avaible locations linked on the OG Github page.     
- This node does not need to be linked to any others. OG will automatically search for and run this event.   

### Display Large Mission Then Exit      
   
This node exits the mission and returns the player to the main menu.     
   
**Extra Information**     
- If the location is left as 'none' the node will run regardless of location.   

### Deactivate Ship      
   
This node deactivates a ship so that is is no longer part of the scene.     
   
**Extra Information**     
- If the location is left as 'none' the node will run regardless of location.   

### Display Dialogue Box      
   
This node pauses the game and displays a dialogue box with a message. When the button on the dialogue box is pressed the box disappears and the game resumes.     
   
**Extra Information**     
- If the location is left as 'none' the node will run regardless of location.   

### Display Large Messgage      
    
This node displays a large message in the middle of the screen, like 'MISSION COMPLETE' or similar for a short period of time.     
    
**Extra Information**     
- If the location is left as 'none' the node will run regardless of location.   

### Display Message      
    
This node sends an in game message i.e. 'Rouge 01: I'm starting my attack run now.'     
    
**Extra Information**     
- You can link an audio file (.wav) to run at the same time the message is sent. Simply make a folder in the custom missions folder. Name the folder 'YOURMISSIONNAME_audio'. Paste your audio file in the folder, type the name of the audio file (without the .wav extension) in the designated area on the node, and select the 'External Audio' option.     
- You can also access several inbuilt audio files. Use the names listed below and select the option 'Internal Audio'.     
- Internal Audio Files: beep01_toggle, beep02_targetlock, beep03_weaponchange,  r2d2, r5   
- If the location is left as 'none' the node will run regardless of location.   

### Display Mission Brieding      
    
This node pauses the game and displays a mission briefing screen with a message.     
    
**Extra Information**     
- At the moment you can only add a message to the briefing screen.     
- WARNING: This node is under development. Expect it to change over time.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ships Hull is Less Than      
     
This function checks the hull of the designated ship and returns true or false according to whether the ship hull is less or more than the designated amount.     
     
**Extra Information**     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship Is Less Than Distance to Other Ship      
     
This function checks the distance between two ships and returns true or false according to whether the ship's distance is less or more than the designated amount.     
     
**Extra Information**     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship Is Less Than Distance to Waypoint      
     
This function checks the distance to waypoint of the designated ship and returns true or false according to whether the ship's distance is less or more than the designated amount.     
     
**Extra Information**     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship is Active      
    
This node checks to see whether a particular ship is active or not.     
    
**Extra Information**     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- This string is case sensitive. If you write 'container' and you are looking for 'Container' the function wont find it.     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship has been disabled      
    
This node checks to see whether a particular ship has been disabled or not.     
    
**Extra Information**     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- This string is case sensitive. If you write 'container' and you are looking for 'Container' the function wont find it.     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship hasnt been disabled      
    
This node checks to see whether a particular ship hasn't been disabled or not.     
    
**Extra Information**     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- This node is useful for checking if a player has finished scanning a group of ships/containers with a similar name.     
- This string is case sensitive. If you write 'container' and you are looking for 'Container' the function wont find it.     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship has been scanned      
    
This node checks to see whether a particular ship has been scanned or not.     
    
**Extra Information**     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- This string is case sensitive. If you write 'container' and you are looking for 'Container' the function wont find it.     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship hasn't been scanned      
    
This node checks to see whether a ship hasn't been scanned or not.     
    
**Extra Information**     
- This node will return a result on the first ship it finds that hasn't been scanned. For example if you type 'Container', the node will check all ships that have 'Container' in the name. If it finds one that hasn't been scanned it returns true.     
- This node is useful for checking if a player has finished scanning a group of ships/containers with a similar name.     
- This string is case sensitive. If you write 'container' and you are looking for 'Container' the function wont find it.     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ship of Allegiance is Active      
    
This node checks to see whether there are any ships active of a particular allegiance i.e. whether there are any imperial ships left in the scene.     
    
**Extra Information**     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- WARNING: The name of this node may change to accurately represent the function it runs.     
- If the location is left as 'none' the node will run regardless of location.   

### If Ships Systesm area Less Than      
     
This function checks the systems of the designated ship and returns true or false according to whether the ship's sytems are less or more than the designated amount.     
     
**Extra Information**     
- This is a branching node. You can intiate a different set of events depending on whether the answer is yes or no.     
- This node will return a result on the first ship that contains the given text. For example, if you have two ships one named 'Container A' and the other 'Container B' and you simply write 'Container' the node will return a result on the first of the two ships it checks.     
- If the location is left as 'none' the node will run regardless of location.   

### Pre-Load Multiple Ships      
    
This node loads multiple ships of the same type     
    
**Extra Information**     
- The name of the ship will automatically be inumerated i.e. Alpha will become Alpha01, the next ship Alpha02 and so on     
- If you write 'random' or 'randomise' for the cargo the game will automatically randomise the ships cargo using preset list     
- For pattern rectanglehorizontal or retangleVertical the shipsPerLine value must be atleast two. If it is less than this the game will automatically change it to 2.     
- Pattern: rectanglehorizontal uses with and length. Height is ignored.     
- Pattern: rectanglevertical uses width and height. Length is ignored.     
- Pattern: arrowhorizontal uses with and length. Height is ignored.     
- Pattern: arrowhorizontalinverted uses with and length. Height is ignored.     
- Pattern: linehorizontallongways uses length. Width and height are ignored.     
- Pattern: linehorizontalsideways uses width. Height and length are ignored.     
- Pattern: linevertical uses height. Width and length are ignored.     
- Pattern: randominsidecube uses width, length, height.     
- If the location is left as 'none' the node will run regardless of location.   

### Pre-Load Multiple Ships from a ships hangar      
    
This node loads multiple ships of the same type from the designated hangar     
    
**Extra Information**     
- The name of the ship will automatically be inumerated i.e. Alpha will become Alpha01, the next ship Alpha02 and so on     
- The ships will not load if the launching ship is not found OR the launching ship has no hangars.     
- Some ships have multiple hangars. To select a particular hangar change the number of the hangar.     
- The hangar numbers begin at 0 not 1. So if you want to load from hangar 2, you need to write 1, and if you want to load from hangar 1 you need to write 0, etc.     
- If you write 'random' or 'randomise' for the cargo the game will automatically randomise the ships cargo using preset list     
- If the location is left as 'none' the node will run regardless of location.   

### Load Multiple Ships on Ground      
    
This loads multiple ships on ground, usually turrets, but can also be used to place normal ships as well     
    
**Extra Information**     
- The name of the ship will automatically be inumerated i.e. Alpha will become Alpha01, the next ship Alpha02 and so on     
- If you write 'random' or 'randomise' for the cargo the game will automatically randomise the ships cargo using preset list     
- For this node to work you need to also use the load terrain event node.     
- You can force the function to load without hitting a tile by using the 'if raycast fails still load function'.     
- If the location is left as 'none' the node will run regardless of location.   

### Load Single Ship      
    
This node loads a single ship     
    
**Extra Information**     
- If you write 'random' or 'randomise' for the cargo the game will automatically randomise the ships cargo using preset list     
- If the location is left as 'none' the node will run regardless of location.   

### Load Single Ship at Distance and Angle From Player      
    
This node loads a single ship at the designated distance and angle from the player.     
    
**Extra Information**     
- If you write 'random' or 'randomise' for the cargo the game will automatically randomise the ships cargo using preset list     
- The angles are euler i.e. 360 degrees beginning at the from of the ship.     
- This not is helpful if you want to deliberately load an enemy ship behind the player for example.     
- If the location is left as 'none' the node will run regardless of location.   

### Load Single Ship on Ground      
    
This node loads a single ship on the ground     
    
**Extra Information**     
- For this node to work you need to also use the load terrain event node.     
- You can force the function to load without hitting a tile by using the 'if raycast fails still load function'.     
- If the location is left as 'none' the node will run regardless of location.   

### Pause Sequence      
    
This function pauses the event sequence for the designated amount of time.     
    
**Extra Information**     
- This node is useful for when you want another function to only run after a set amount of time. i.e. waiting for a ship to be loaded before runing a check.   

### Play Music Track      
    
This function plays the selected track on repeat.     
    
**Extra Information**     
- This node will fade out the current track while fading in the new track.     
- If loop is set to false the track will play once and then stop, if set to true it will repeat.     
- Select none if you want the music to fade out.     
- If the location is left as 'none' the node will run regardless of location.   

### Pre-Load Asteroids      
    
This node loads asteroids in the scene.     
    
**Extra Information**     
- The X,Y,Z values set the centre of the asteroid field.     
- Number: the number of asteroids.     
- Type: selects the type of asteroids/debris to load.     
- Width, Height, Length set the bounds in which the asteroids will be loaded     
- MinSize and Maxsize are the minimum and maximum possible scale of the generated asteroids.     
- MinSize and Maxsize are the minimum and maximum possible scale of the generated asteroids.     
- Preferene and Percentage: sets the percent to which the generator should prioritise a certain size of asteroid. This is use to create a variegated asteroid field with features rather than a uniform field.     
- Seed: allows you to generate the same field each time, by typing in the same seed number and setting the same values.     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Planet      
   
This event tells the scene to load the planet that is at the location defined in the loadscene event.     
   
**Extra Information**     
- Remove this node if you want to load a scene without a planet... i.e. Alderaan     
- No data is need for this event. OG simply looks to see if it is there or not.     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Planet      
    
This event tells the scene to load the terrain with the selected heightmap and material.     
    
**Extra Information**     
- Remove this node if you want to load a scene without a terrain     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Multiple Ships      
    
This node loads multiple ships of the same type     
    
**Extra Information**     
- The name of the ship will automatically be inumerated i.e. Alpha will become Alpha01, the next ship Alpha02 and so on     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.     
- If you write 'random' or 'randomise' for the cargo the game will automatically randomise the ships cargo using preset list     
- For pattern rectanglehorizontal or retangleVertical the shipsPerLine value must be atleast two. If it is less than this the game will automatically change it to 2.     
- Pattern: rectanglehorizontal uses with and length. Height is ignored.     
- Pattern: rectanglevertical uses width and height. Length is ignored.     
- Pattern: arrowhorizontal uses with and length. Height is ignored.     
- Pattern: arrowhorizontalinverted uses with and length. Height is ignored.     
- Pattern: linehorizontallongways uses length. Width and height are ignored.     
- Pattern: linehorizontalsideways uses width. Height and length are ignored.     
- Pattern: linevertical uses height. Width and length are ignored.     
- Pattern: randominsidecube uses width, length, height.   

### Pre-Load Multiple Ships on Ground      
    
This loads multiple ships on ground, usually turrets, but can also be used to place normal ships as well     
    
**Extra Information**     
- The name of the ship will automatically be inumerated i.e. Alpha will become Alpha01, the next ship Alpha02 and so on     
- For this node to work you need to also use the load terrain event node.     
- You can force the function to load without hitting a tile by using the 'if raycast fails still load function'.     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Single Ship      
   
This node loads a single ship     
   
**Extra Information**     
- If you write 'random' or 'randomise' for the cargo the game will automatically randomise the ships cargo using preset list     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Single Ship on Ground      
   
This node loads a single ship on the ground    
   
**Extra Information**     
- For this node to work you need to also use the load terrain event node.     
- You can force the function to load without hitting a tile by using the 'if raycast fails still load function'.     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Set Galaxy Location      
   
This sets the moves the starfield camera to the designated location in the starfield     
   
**Extra Information**     
- You can simply type in the name of the planet where you want scene to be i.e. 'Alderaan' and the game will automatically supply the correct location or you can manually enter the coordinates.      
- If you use the 'search' mode you don't need to enter any coordinates. Open Galaxy will autmotically supply the correct coordinates if the planet exists.     
- The galaxy is 15000 units by width, 15000 units by length, and 15000 units by height. So the coordinates you enter will need to be smaller than this.     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Set Hud Colour      
   
Sets the colour parts of the Hud using a html colour code beginning with # i.e. The default colour is #ff0000 (red).     
   
**Extra Information**     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.    

### Pre-Load Set Scene Radius      
   
This sets how far players can fly from the center of the scene before they are turned around     
   
**Extra Information**     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Pre-Load Set Skybox      
   
This sets the sky to the designated skybox and can toggle the star field on and off.     
   
**Extra Information**     
- Preload events do not need to be linked to any other events. OG will search for and run them in the correct order when loading a location.   

### Set Cargo      
   
This function sets the ships cargo.     
   
**Extra Information**     
- This function will affect any ship whose name contains the designated string.     
- This function is particulary useful when making group of ships where you want one ship to have a specific cargo.     
- If you write 'random' or 'randomise' the game will automatically randomise the ships cargo using preset list     
- If the location is left as 'none' the node will run regardless of location.   

### Set Control Lock      
     
This function locks the controls on the designated ship which prevents the ship from steering, changing current ship settings (i.e. speed), or firing weapons.      
     
**Extra Information**     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Follow Target      
    
This function sets the designated ship for the ship to follow in formation.     
    
**Extra Information**     
- This function will affect the first target ship it finds, and then any other ship (that is not the designated target ship) whose name contains the designated string will follow it.     
- For example you can set the target ship to 'Alpha01' and then you can set the following ship to 'Alpha' and this will cause all ships with alpha in their name to follow alpha 1.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Objective      
   
This function adds, cancels, completes an objective. It can also clear all objectives.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Ship Allegiance      
   
This function changes the designated ship to the designated allegiance     
   
**Extra Information**     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Ship Levels      
    
This function allows you to manually modify the ships levels i.e. the hull, the shields, the systems, and wep     
    
**Extra Information**     
- If you don't want to modify a level you can leave it as 'nochange'.     
- The game will automatically reduce a level that is inputted above a ships rating. i.e. if a ships hull is rated to 100 and you input 110, the game will automatically reduce the inputed amount to 100.     
- This node shouldn't be confused with the 'setshipstats' which actually changes the ships rating i.e. can increase or decrease the amount of damamge a ship can take.     
- This node is particularly helpful if you wish to reactivate a ship that has been disabled.   

### Set Ship Stats     
    
This function allows you to modify the ships stats to make the ship faster, slower, more maneurability, etc     
    
**Extra Information**     
- All values are percentages.     
- Acceleration: How quickly the ship speeds up and slows down.     
- Speed: How fast the ship can go.     
- Maneuverability: How quickly the ship can turn.     
- Hull: How much damage the ship can take.     
- Shield: How strong the ships shields can be.     
- Laser Fire Rating: How quickly the ship fires it lasers.     
- Laser Power: How strong the individual lasers are.     
- WEP: Power of the ships boost.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Ship Target      
    
This function sets the designated ship to the designated target.     
    
**Extra Information**     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Ship Target To Closest Enemy      
    
This function sets the designated ship target to the closest enemy target.     
    
**Extra Information**     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Ship To Invincible      
     
This function sets the designated ship to invincible.     
     
**Extra Information**     
- A ship that is set to invincible will still receive damage until it only has 5 points of health left.     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Torpedoes      
     
This function set the type and number of torpedoes a ship has.     
     
**Extra Information**     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.   

### Set Waypoint      
    
Allows you to set the position of the ships waypoint     
    
**Extra Information**     
- Every ship has a waypoint. Settings its position can be useful for a number of purposes.     
- You can check a ships distance to its waypoint using the 'ifshipislessthandistancetowaypoint' function.     
- You can direct an ai ship to fly toward its waypoint by setting the ai override to 'movetowaypoint'.     
- This function will affect any ship whose name contains the designated string.     
- If the location is left as 'none' the node will run regardless of location.

### Split Event Series      
   
This is splits an event series into two, three, or four new event series     
   
**Extra Information**     
- This node is particulary helpful when you want several events to occur concurrently in response to a specific event.     
- You can have as many event series as you want. 

### Start Event Series      
   
This is the first node in an event series. OG looks for this node to tell it which event to run first.     
   
**Extra Information**     
- All standard event nodes must be linked in a chain beginning with this a 'startevenseries' node to run.     
- You can have as many event series as you want.     
- This node is particulary helpful for creating different series of events for primary and secondary objectives.     
- This node is not required for pre-event nodes.     