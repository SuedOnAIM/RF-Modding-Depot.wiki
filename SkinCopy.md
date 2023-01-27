# About
Makes skinned mesh renderer use the same skin as the bots.
![image](https://user-images.githubusercontent.com/8041921/214979429-8c670515-f21b-4cbc-aaea-c90affc8ee79.png)  
![image](https://user-images.githubusercontent.com/8041921/214979339-31856ca0-0691-49aa-b6ea-3d0248ce32fa.png)  
  
Useful for "cutscenes" or making narrative content within your map.  
This script can be performance intensive if used on many skinned mesh renderers.  

# Set Up
Export your skinned mesh renderer with these FBX settings.  
![image](https://user-images.githubusercontent.com/8041921/214979719-7060421e-eacc-42b9-8fa8-22786bdc074b.png)

![image](https://user-images.githubusercontent.com/8041921/214979599-44afcc1e-7e45-42ab-b869-f8e7d7b14da4.png)
Does not require any targets.

Skins can be changed to match specific teams by editing the script.
![image](https://user-images.githubusercontent.com/8041921/214979969-da5ce40d-c932-4cbd-a5e6-bb8165a5761f.png)  
Team.Blue = Eagle Team's skin  
Team.Red = Raven Team's skin  
Player.actor.team = Player team's skin  