Each permission this plugin uses:

## Every Particle
> `particlehats.particle.all`  
> Gives the player permission for every particle / hat you create

## Specific Particles
> `particlehats.particle.[name]`  
> You have the option to give particles a unique permission when creating them. You can use this to give players
> permission for a specific particle.
>
> The permission `particlehats.particle.vip` can be used to give players permission to the example below:
> ```
> items:  
>   "10":
>     id: REDSTONE
>     particle: reddust
>     permission: vip
> ```
>
> Every particle has a `permission` tag assigned to them, if you do not specify this property it will default to `all`

## World Permission
> `particlehats.world.[world name]`  
> When you enable world restriction in `config.yml` only players with this permission can use particles in that world.

## Commands:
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
