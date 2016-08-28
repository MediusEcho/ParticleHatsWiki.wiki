### Types are also known as Effects within the plugin. Some types can be toggled between static and animated.

If you are changing the type through the menu editor, you can easily switch modes. If you decide to edit a menu through its .yml file then you will need to add "animated: true|false" to a particle if you want it to loop

If you are editing a particles type through the config file then make sure to include 'animated: <true|false>' to choose between loop and single mode. This value will automatically get added if you edit the particle through the in-game editor.
***
### Halo [Single | Loop]
```
@single - This mode will display all the particles at once  
@loop - This mode will slowly loop through all the particles animating the type  
```
This type displays a ring of particles around the player. Changing the location will affect where this type is displayed.
![Halo](http://i.imgur.com/oZEGqur.png)
***
### Trail
This type displays random particles in a close group. Changing the location will affect where this type is displayed.
![Trail](http://i.imgur.com/LPcKJL3.png)
***
### Cape
This type will display a cape on the players back, and will rotate as the player rotates.
![Cape](http://i.imgur.com/FFFBkjQ.png)
***
### Wings
This type will display wings on the players back, and will rotate as the player rotates.
![Wings](http://i.imgur.com/kpY3id3.png)
***
### Vortex [Single | Loop]
```
@single - This mode will display all the particles at once  
@loop - This mode will slowly loop through all the particles animating the type
```
![Vortex](http://i.imgur.com/PzPJAUN.png)
***
### Arch [Single | Loop]
```
@single - This mode will display all the particles at once  
@loop - This mode will slowly loop through all the particles animating the type
```
This type displays 3 rows of particles that arch over the players head. This type will also rotate with the player.
![Arch](http://i.imgur.com/TLD78su.png)
***
### Atom [Single | Loop]
```
@single - This mode will display all the particles at once  
@loop - This mode will slowly loop through all the particles animating the type
```
This type displays 3 rings around the player in an Atom shape.
![Atom](http://i.imgur.com/Ve5BULb.png)
***
### Sphere [Single | Loop]
```
@single - This mode will display all the particles at once  
@loop - This mode will slowly loop through all the particles animating the type
```
This type displays a complete sphere around the player.
![Sphere](http://i.imgur.com/8eb6mKt.png)
***
### Crystal
This type will display a crystal above the players head. It will also follow any head movements to always remain above the player.
![Crystal](http://i.imgur.com/Y7ue1iV.png)
***
### Helix [Single | Loop]
```
@single - This mode will display all the particles at once  
@loop - This mode will slowly loop through all the particles animating the type
```
This type will display 3 lines that vertically wrap around the player.
![Helix](http://i.imgur.com/BCNIXtN.png)
***
### Fixed Halo (Fixed_Halo)
This type will display a Halo that always remains above the players head.
![Fixed Halo](http://i.imgur.com/LhwFJuh.png)