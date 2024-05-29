Our mission now has a start and end, in this tutorial we'll start adding some basic events so that the mission has a bit of narrative.

In this tutorial we'll learn how to:
- Set the target of the player ship
- Display a message 
- Make a ship jump out of hyperspace

### 1. Set the target of the player ship

A. In the mission editor open the mission you made in the previous two tutorials

B. Open the _Add Event Node_ window, scroll down, and add the _setshiptarget_ node. Fill in the details as follows:
> Time: 2  
> Location: Kessel  
> Ship: Alpha  
> Target: falcon  

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/01b05cea-7da4-4e2f-bf9c-8e2d68237948)

This node will automatically select the _falcon_ as the target for the ship _Alpha_ (the player ship) two seconds after the previous node has run.

C. The _displaymissionbriefing_ node is currently connected to the _ifshipisactive_ node. Click on the _ifshipisactive_ input and the two nodes will disconnect. You will need to redrag the true output back to the input on the _ifshipisactive_ node after this.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/a8cbd62a-2760-4a42-9954-94290a06178d)

D. Now connect the _displaymissionbriefing_ to the _setshiptarget_ node and then connect the _setshiptarget_ to the _ifshipisactive_ node.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/eb73b9f6-9e71-48de-b7d3-f5ba14b68e4e)

You can now save your mission and play it, the falcon will now be automatically select two seconds after you start the mission.

**Note:** Selecting targets for the player isn't necessary but it can help orient them more quickly. You can also set the target for ai players.

### 2. Display a message

A. Open the _Add Event Node_ window, scroll down, and add the _displaymessage_ node. Fill in the details as follows:
> Time: 5  
> Location: Kessel  
> Message: YT-1300 Freighter, this is your first and final message, power down or be destroyed.  

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/2b0ff17d-2563-4821-9be5-8f71b4c37fd9)

B. Connect the _displaymessage_ node between the _setshiptarget_ node and the _ifshipisactive_ node.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/2c764174-b9ba-4c34-9594-a842809541bd)

You can now save your mission and play it. The message will be displayed five seconds after the previous node is run.

### 2B. Optional: Add an Audio File to your message

A. Go back to the _displaymessage_ node and fill in the following details.
> Audio File: Audio02  
> Internal File: false  

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/1966dd8f-d28c-44ee-8570-e3e2a0b43794)

B. In your file manager in Windows navigate to the following address: _C:\Users\YOURWINDOWSUSERNAME\AppData\LocalLow\OGTeam\Open Galaxy\Custom Missions_

<!-- markdownlint-disable-line --> C. Create a new folder with the name of your mission followed by '_audio' i.e. 'Tutorial Mission_audio'
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/f5d3d7d7-d966-4570-83d8-4d7089dc045d)
   
D. Add your audio file to the folder  

You can download a premade audio file here: https://file.io/APOF3egvopHC

**NOTE:** Your audio file should be in .wav format and should have the same name that you wrote in the node, in this case 'Audio02'.

You can now save your mission and play it. The message will now play with audio.





