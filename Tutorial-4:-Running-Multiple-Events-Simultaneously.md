![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/fff327ab-c8d1-4be6-9207-924662146dc4)
  
In this tutorial we'll look at two different methods for running events simultaneously.
  
In this tutorial we'll learn how to:
- Start more than one event series
- Split an event series into two or more event series

### Method 1: Use multiple _starteventseries_ nodes

A. In the mission editor open the mission you made in the previous two tutorials

B. Open the Add Event Node window, scroll down, and add another _starteventseries_ node.  
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/c1e4ef48-4745-44cf-a29e-1b69ccc6b7c1)
  
C. Disconnect your _ifshipisactive_ node from the display message node and connect it instead to the new _starteventseries_ node

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/47aa85f0-7f28-4ddb-979f-6857506d0c84)

You can now save your mission and play it and it should feel exactly the same as before, but there is a difference. The game will now exit the mission as soon as the falcon has been destroyed, regardless of whether the events in the first series are complete or not.

**Note:** You can add as many _starteventseries_ as you want. They can be useful for adding background activity to your mission that you want to keep out the main mission event series, such as commercial traffic jumping in and out the system.

But there is another way to create new event series that may be more useful.

### Method 2: Use the _spliteventseries_ node

A. In the mission editor open the mission you made in the previous two tutorials.

B. Delete the second _starteventseries_ node we made and add instead a _spliteventseries_ node
  
![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/4aab1f80-3d6d-498e-89b4-2efc2af30c50)  
  
C. Connect the _displaymessage_ node to the _spliteventseries_ node

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/aefd3428-3db6-42f9-a52f-6f3393c95c58)

D. Now disconnect the _ifshipisactive_ node, the _loadsingleship_ node, and the _exitmission_ node from each other.

E. Connect the _next event 1_ output to the _loadsingleship_ node and the _next event 2_ output to the _ifshipisactive_ node, and the _ifshipisactive_ node to the _exitmission_ node.

![image](https://github.com/MichaelEGA/Open-Galaxy/assets/67586167/b3e9c941-3e91-4a2c-bfb8-188d676a9352)

You can now save your mission and play it. What's the difference? The star destroyer will now load regardless of whether the falcon has been destroyed or not, and the game will exit the mission when the falcon is destroyed regardless of whether the star destroyer has jumped in or not.

**Note:** This can be helpful if you want to run a check to see if a ship has been destroyed, but also want the events of the mission to continue.