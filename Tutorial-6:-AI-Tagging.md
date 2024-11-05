![image](https://github.com/user-attachments/assets/58a24bc7-d660-4a96-b245-5c995ac8badc)

In this tutorial we'll learn about adding ai tags to different ai ships to control their behaviour.

In this tutorial we'll learn how to:
- Make a set of ships attack with Torpedoes
- Make a set of ships prefer to attack large ships over small ships.

### 1. Add Transports and Ships

A. Add the node _preload-loadmultipleships_.
> Time: 5  
> Location: Hoth  
> x: 0  
> y: 0  
> z: 0  
> xRot: 0  
> yRot: 0  
> zRot: 0  
> type: gr75transport  
> allegiance: rebel  
> number: 4  
> shipsperline: 2  

This will load four _gr75transports_

B. Now we need to load the player ship.
> Time: 5  
> Location: Hoth   
> x: 0  
> y: 0  
> z: 1000  
> xRot: 0  
> yRot: 0  
> zRot: 0  
> type: xwing  
> allegiance: rebel  
> number: 4  
> shipsperline: 2  

### 2. Add enemy ships

A. Open up the previous mission we made in tutorial 6

B. Add a new _starteventseries_ node and then add a _loadmultipleshipsonground_ node and join then together.

![image](https://github.com/user-attachments/assets/6afb7a91-d291-42d6-a33f-7efebc7d9434)

**Note:** We're using a _loadmultipleshipsonground_ node not a _preload-loadmultipleshipsonground_ node, because we want the ships to load during the mission not when the location is loaded.

C. Fill in the following details on the _loadmultipleshipsonground_ node.
> Time: 15  
> Location: Hoth 
> x: 0
> y: 0
> z: -5000
> xRot: 0
> yRot: 0
> zRot: 0 
> type: tiebomber  
> name: Beta  
> number: 4  
> ships per line: 2  
> laser color: green  

![image](https://github.com/user-attachments/assets/5b07727c-fec5-43c6-a140-fa31070af5c3)

This will now cause 4 Tie Bombers to load, 15 seconds after the mission starts, 100m above the ground, and 5000m from the centre on the x-axis.

**Note:** When we load multiple ships the game will automatically inumerate the name of the ship, i.e. if you call your ships Alpha, then the first ship will be called Alpha01, the second Alpha02, etc.

### 3. Change names of freighters and player ship

A. Change the name of the player ship from Alpha to Rogue01.

![image](https://github.com/user-attachments/assets/2f989df6-f803-4f48-b231-44752c63b7a8)

B. Change the name of the freighters from Alpha to Transport.

![image](https://github.com/user-attachments/assets/a953a6d8-0df6-472c-b3ca-5b1951e2e855)

You can now save your mission and play it. The Tie Bombers will appear after 15 seconds, they will attack the player and the freighters with lasers.

### 4. Make the Tie Bombers attack the freighters with Torpedos

A. Add an _addaitagtosmallship_ node and connect it to the _loadmultipleshipsonground_.

![image](https://github.com/user-attachments/assets/fd304736-e4eb-4a06-b9e1-54443657b34a)

B. We want to change the behaviour of the Tie Bombers so that they attack the freighters with torpedoes. So fill in the following details.
> Time: 1  
> Location: Hoth  
> Name: Beta  
> Weapons: singletorpedo  
> Pattern: strafewithdraw  
> targeting: targetallpreferlarge  

![image](https://github.com/user-attachments/assets/878c091a-4b32-4a57-8a0a-6c33237e39a8)

**Note:** It's important that we wait at least 1 second after loading ships in the scene before running a node that will affect those ships. Otherwise the ships may not have finished loading before we try to change their behaviour and will load with their default behaviour.

- _singletorpedo_ means that the bombers will only use one torpedo at a time, if the ship runs out of torpedos or just doesn't have them it will default to lasers.  
- _strafewithdraw_ means that the bombers will fire at their target from a distance and then withdraw again when they get too close until they again reach the optimal distance to attack. This is the ideal attack method when attacking a large ship.  
- _targetallpreferlarge_ means that the bomber will select an enemy largeship (capital ship or freighter) as their target, and will only select smaller enemy ships when there are no more enemy largeships. If you want the bombers to attack a specific largeship (or smallship) you will need to use the _setshiptarget_ node.  
  
*Note:** If we only wanted to affect one bomber we would set the name of the node to that particular bomber. We loaded 4 bombers and called them Alpha so we know that there will be four bombers with the names Alpha01, Alpha02, Alpha03, and Alpha04 in the scene.

Now we've created a mission where the aim is for the player to defend the four transports from the attack Tie Bombers. You can save it and play it or you may want to now add some dialogue, a mission briefing, and an ending to the mission.