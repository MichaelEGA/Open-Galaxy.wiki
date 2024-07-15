![image](https://github.com/user-attachments/assets/eb458da9-f24f-4c55-99b6-2638027fbc91)

In this tutorial we'll create a terrain with a snowy texture and load some ships over the terrain.

In this tutorial we'll learn how to:
- Load a terrain
- Make a blue sky skybox
- Load ships over terrain

### 1. Load a terrain 

A. Create a new mission with a blank graph _file -> new_.

B. Create a _campaigninformation_ node and fill in the following details
> - Campaign: Tutorials  

![image](https://github.com/user-attachments/assets/ff83259e-e8dd-42c3-9f48-6e5cd126ce77)

C. Create _createlocation_ node and fill in the following details
> - Location: Hoth  
> - Start Here: true  

![image](https://github.com/user-attachments/assets/b15cda46-de78-4e64-b040-fd3f512a0dd0)

D. Add a _preload-loadterrain_ node and fill in the following details
> - Location: Hoth
> - terrain: Flat01
> - material: Snow01
> - position: -2000

![image](https://github.com/user-attachments/assets/6c2a673d-165f-474a-95cf-c49c57728f3a)

This will create a terrain in the location _Hoth_ using the terrain _Flat01_ and it will apply the material _Snow01_ to the terrain and it will position the terrain -2000m below the centre point of the scene.

### 2. Make a blue sky skybox

A. Add the node _preload-skybox_ and fill in the details as follows:
> - Location: Hoth
> - mode: sky_blue01
> - stars: false

![image](https://github.com/user-attachments/assets/88ceb8ae-f30f-453f-a965-194748e5ae55)

The terrain will now load with a blue sky skybox and wont load the starfield.

### 3. Load Ships Over Terrain

You can just use the normal loading ship loading functions with the terrain but because the level of the terrain changes there's always a bit of trial and error making sure your ships load at the right height above the terrain, neither under it, nor to high, but there is a better function for this.

A. Add the node _preload-loadmultipleshipsonground_. This node will check where the ground is and will then load the ship the designated number of meters above the ground. Fill in the details as follwing.
> - Location: Hoth
> - type: gr75transport
> - allegiance: rebel
> - number: 4
> - above ground: 100
> - shipsperline: 2

![image](https://github.com/user-attachments/assets/482fee51-36b2-496d-b6a0-1f6084614796)

This will load four _gr75transports_ at a height of 100m over the terrain.

B. Now we need to load the player ship. Unfortunately, the _preload-loasingleshiponground_ node doesn't exist yet. So we'll just have to use the normal node and guess the correct the height and hope we're right! Add a _preload-loadsingleship_ node and fill in the following details.
> - Location: Hoth
> - y: 1000
> - type: snowspeeder
> - allegiance: rebel
> - isAI: false
> - runOnce: true

![image](https://github.com/user-attachments/assets/4c192b04-43ae-4cdd-807d-6b0f067d4fc9)

C. Save your mission as 'Tutorial_06' or whatever you want to call it.

Now you can exit back to the main menu and you mission should appear in the _tutorials_ campaign. When you load it, you should have a snowy terrain, four transports, and the player should be in a snowspeeder.