_Versions are sorted from newest to oldest. The topmost one will always be the patch, minor or major we are currently working on_

#Version 0.0.4

##Added
+ Added Splash Screens! Yes, they are a bit annoying but we demand that you see our logo and SFML's (also they're skip-able)
+ Added Health to player's ship. This is created with the latest technology in hp-displaying (it changes color)
+ Added Explosions when shooting space debris (asteroids)

##Fixes
* Asteroids now spawn with a randomized velocity
* Shooting is back, we just did some under the hood stuff that makes it work better with the sytem (Bullet Manager)



#Version 0.0.3

##Fixes
+ Stars now spawn continuously
+ Stars now simulate depth
+ Asteroids now spawn continuously
+ Asteroids now have different sizes
+ TextureBank now reads all textures from a JSON-file allowing players to edit the look of the game 

#Version 0.0.2
##Added
+ Added fuel for player, if the fuel tank reaches zero you will be unable to move
+ Added Space Stations that the Player can enter and leave
+ Added simple shooting mechanics

##Removed

##Fixes
* Fixed positioning of the gui
* GUI Is now able to warn the player for dangers (If fuel reaches lower than 10 it will highlight the fuel info)
* Fixed Crash when flying far away from the Space Station