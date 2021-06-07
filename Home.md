# Welcome to the DIY_VR wiki!



## Things that you need for making the VR headset
 ###  Hardware :-
   1. monitor
   2. 3d orientation sensor.(we used MPU6050)
 ###   Firmware :- 
   arduino transferring and receiving hardware data and game data 
 ###  Software (driver) – converting data to a game format.

***

## Things that you need basic knowledge in , in case you want to change things in the driver 
???
??
??

***

## Steps for installing the driver 
1) clone the repository to you PC .
2) check  what USB port you are using.
3) in the file that you cloned go to  driver->VR_Driver->sample->resources->settings  , open the "default.vrsettings" you will see this

![‏‏צילום מסך (14)](https://user-images.githubusercontent.com/57416873/121029474-48d52880-c7b1-11eb-8847-f6e7466d82ee.png) .

in here change the "port" to the one you are using .(instead of "COM4" ).

4) copy the "sample" file in our repository. 
5) If you are using steamVR ,go to steam file in your program file -> steamapps -> common -> SeamVR -> drivers . 
6) paste the "sample" file in the drivers folder from the path in step 4 .
(you can change our driver name from "sample" to any name you want ,but don't name it as one of the existing drivers in steamVR drivers folder ) 
