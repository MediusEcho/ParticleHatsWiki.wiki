Each permission this plugin uses:

***
##Particles:  
```
- particlehats.particle.all
Grants permission to use all particles  
  
- particlehats.particle.<custom>  
When you create a new particle for your menu, you can set a custom permission  
that will only apply to that particle.  
This will allow you to create groups of particles that only certain players can use.
```
***  
##Commands:
```
- particlehats.command.h (/h)  
Allow players to open the particle menu
  
- particlehats.command.help (/h help)
Allow players to open the help menu
  
- particlehats.command.list (/h list)
Allow players to open the supported particles list
  
- particlehats.command.reload (/h reload)
Allow players to reload the plugin
  
- particlehats.command.toggle (/h toggle)
Allow players to toggle their particles on/off
  
- particlehats.command.clear (/h clear)
Allow players to remove any active particles they have equipped
  
- particlehats.command.create_menu (/h create <name>)
Allow players to create new menus
  
- particlehats.command.edit (/h edit <name>)
Allow players to edit any menu they wish
  
- particlehats.command.edit.<name> (/h edit <name>)
Allow players to only edit a specific menu
  
- particlehats.command.set (/h set <player> <particle> <type> <location>)
Allow players to equip other players through this command
  
- particlehats.command.open (/h open <name>)
Allow players to open specific menus instead of going through /h
  
- particlehats.command.open_other (/h open <player> <name>)
Allow players to open menus for other players
  
- particlehats.command.all
Allow players to use any command
```
***
##Worlds:
```
- particlehats.world.<world name>
Allow particles to be displayed in this world
* Only works if you have "check_world_permission" set to true in config.yml
```
