# About
Heals the player when the weapon fires  
[SelfHeal script can be found here.](https://github.com/SuedOnAIM/RF_Mapmaking-related-scripts/blob/main/SelfHeal.lua)  

[![youtube thumbnail](https://i.ytimg.com/vi/9P1HI6G6Jqc/hqdefault.jpg)](https://youtu.be/9P1HI6G6Jqc)     



# Set Up
![image](https://github.com/SuedOnAIM/RF_Mapmaking-related-scripts/assets/8041921/112fe1d2-be81-4ebd-85c3-7735b24a4e3f)  
Add a "Data Container" component to your game object with the "Weapon" component  
Add two floats to the Data Container  


"healAmount" - Determines how much HP is restored  
"healTimer" - Delays the healing effect until the timer reaches zero   
(set Value to zero to make healing instant)