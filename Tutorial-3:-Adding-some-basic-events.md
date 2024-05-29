Our mission now has a start and end, in this tutorial we'll start adding some basic events so that the mission has a bit of narrative.

In this tutorial we'll learn how to:
- Set the target of the player ship
- Display a message 
- Make a ship jump out of hyperspace

### 1. Set the target of the player ship

A. In the mission editor open the mission you made in the previous two tutorials

B. Open the _Add Event Node_ window, scroll down, and add the _setshiptarget_ node. Fill in the details as follows:
> Location: Kessel  
> Time: 2  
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