![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/339e0df3-9cb0-403e-8a46-00abf7b2ce88)  

In this tutorial we'll get the player ship to jump from one location to another.

In this tutorial we'll learn how to:
- Create a new mission
- Create two locations
- Preload the skybox and planets for two different locations
- Preload asteroids (Optional) 
- Preload the player ship and nav buoys
- Check distance between two objects
- Make the player ship jump from one location to another

### 1. Create A New Mission

A. For this tutorial we're going to make a new mission, if you already have a mission open in the mission editor, you can select _file -> new_ to create a fresh graph, otherwise if you've just opened the mission editor it should already be blank.

B. Add the _campaigninformation_ node and fill in the following information
> - Campaign: Tutorials
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/31c457b7-0f04-44ab-862c-407f045b650c)  
  
### 2. Create Two Locations

A. Now we want to make two locations for the mission, so add two _createlocation_ nodes. Make the first location _Tatooine_ and the second location _Alderaan_  

> - _Location:_ Tatooine  
> - _Start Here:_ true  

> - _Location:_ Alderaan  
> - _Start Here:_ false  
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/a23d001e-ddc6-49ce-bab1-60efad3bd310)

B. If you haven't already set the _Start Here_ settings on the Tatooine node to _true_.

By setting _Start Here_ to true on Tatooine we're telling the game we want the player to start in this location.

**Note:** There always needs to be one _createlocation_ in a mission file that has _Start Here_ set to _true_ for the mission to run.

### 3. Preload the starfield and planets for two different locations

A. Now we want the skybox to look different in both locations so add two _preload setskybox_ nodes. And input the following details
  
> - _Location:_ Tatooine
> - _mode:_ space_nebula01  
> - _stars:_ true  

> - _Location:_ Alderaan  
> - _mode:_ space_nebula02  
> - _stars:_ true  
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/f9236360-fcd4-428f-89c6-36884fcd4813)

**Note:** A preload function always loads before the player enters that location. You tend to use preload functions for any static objects that help set the scene (skybox, planets, buoys) or ships that will always be present in a location and won't be destroyed. It is also used for loading the player ship.

B. Now we want two planets in both locations that are different. So add two _preload planet_ nodes. And then input the following details:

> - _Location:_ Tatooine
> - _distance:_ 50
> - _planet:_ Desert01 (or whatever you want)
> - _clouds:_ none
> - _atmosphere:_ orange01
> - _rings:_ none

> - _Location:_ Alderaan
> - _distance:_ 50
> - _planet:_ habitable01 (or whatever you want)
> - _clouds:_ clouds01
> - _atmosphere:_ blue01
> - _rings:_ none

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/cd6f2fc2-077e-420c-af4e-f83d37966138)

### 3B. Load an asteroid field instead of a planet for Alderaan

You can load planets and asteroid fields at the same time. But for movie authenticity it might be fun to replace the planet Alderaan with an asteroid field.

A. Remove the _preload loadplanet_ node for Alderaan and create instead a _preload asteroidfield_ node. And then fill in the details as follows.
  
> - _Location:_ Alderaan  
> - _number:_ 1000
> - _preference:_ large 
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/e51d63f7-b894-4707-9261-a01373760596)
  
Now you will have an asteroid field where there should have been a planet!

### 4. Preload the player ship and nav buoys

A. Now we need to create two nav buoys, one for Alderaan and on for Tatooine, so add two _preload loadsingleship_ nodes. And fill in the details as follows:

> - _Location:_ Tatooine  
> - _z:_ 5000  
> - _type:_ navbuoy  
> - _name:_ b11  
> - _allegiance:_ independent  
> - _exiting:_ false  
> - _isAI:_ true  
> - _run once:_ false  

> - _Location:_ Alderaan  
> - _z:_ -5000  
> - _type:_ navbuoy  
> - _name:_ b12  
> - _allegiance:_ independent  
> - _exiting:_ false  
> - _isAI:_ true  
> - _run once:_ false  

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/e69ae037-e92a-4763-b8d3-577bf96ebf55)

B. Now we need to create the player ship. So add another _preload loadsingleship_ node.

> - _Location:_ Tatooine  
> - _type:_ z95headhunter  
> - _name:_ Alpha01 
> - _allegiance:_ rebel  
> - _exiting:_ false  
> - _isAI:_ false  
> - _run once:_ true 
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/2fcbeed9-1168-4bf8-aa26-2e2772d64e9e)

**Note:** For the player you need to set the _run once_ setting to _true_. This tells the game that if the player comes back to this location after jumping to another location not to load ANOTHER player. Preload functions load every time a location is loaded, unless you set _run once_ to true.

### 5. Check the distance between two objects

Now we want to repeatedly check the distance between the player and the navbuoy. And when the player is within less than 1000 metres we want the ship to jump from Tatooine to Alderaan. To do this we need to run a check. 

A. So first of all, add a _starteventseries_ node. And then add a _ifshipislessthandistancetoothership_ node. And link them together. Then fill in the details as follows.  
  
> -  _Time:_ 2
> -  _Location:_ Tatooine  
> -  _shipA:_ Alpha01  
> -  _shipB:_ B11  
> -  _is less than:_ 1000  

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/abec15df-1196-4c37-a07a-df1fdf1ffe5f)

B. Now if our is not less than 1000 meters to the buoy we want it to run the check again, and again, repeatedly until it is. So drag the _false_ output back to the node's input like this:

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/08952e1b-045b-425a-aa16-12eca138a202)

**Note:** We don't want the game to run the check every frame (that's a waste of processing power that will hurt the games performance), just every few seconds or so. So that's why we've set the _time_ to 2. This ensure the node will only run once every 2 seconds. As opposed to 120 times or something like that.

### 6. Make the player ship jump from one location to another

A. Add a _changelocation_ node and link it to the true output of the _ifshipislessthan_ node. And then fill in the details as follows.
  
> - _Time:_ 0  
> - _Location:_ Tatooine 
> - _Jump to:_ Alderaan  

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/4cf563ca-bac3-462a-8957-2c8a2fb98ce7)

**Note:** You can also define the rotation and position of the ship when it comes out of hyperspace.  
  
**Note:** This node is only for the player ship, it does not affect non-player ships. If you want a non-player ship to jump out of the system use the _activatehyperspace_ node. Note this will cause the ship to jump and then it will simply be removed from the scene. If you want the non-player ship to then appear in another location you will need to load is using the _loadsingleship_ node.

You can now save you mission as _Tutorial02_ and play it. You should be able to fly your ship towards the buoy, and when you are within 1000m you ship will jump from Tatooine to Alderaan.

You may now also like add some other features to you mission that we learnt in previous tutorials such as automatically selecting the buoy for the player.


