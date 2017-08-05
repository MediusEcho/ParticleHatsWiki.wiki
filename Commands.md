## Content
> * [Base Command](#main-command)
> * [Help Command](#help)
> * [Reload Command](#reload)
> * [List Command](#supported-particles)
> * [Toggle Command](#toggle-particles)
> * [Clear Command](#clear-command)
> * [Set Particle](#set-particle)
> * [Create Menus](#create-menu)
> * [Edit Menu](#edit-menu)

## Main Command
> `/h`  
> permission: `particlehats.command.h`
>
> Opens the first menu assigned in `menu_index.yml`

## Help
> `/h help`  
> permission: `particlehats.command.help`
>
> Shows all available commands in-game

## Reload
> `/h reload`  
> permission: `particlehats.command.reload`
>
> Reloads any changes made to the plugin

## Supported Particles
> `/h list`  
> permission: `particlehats.command.list`
>
> Opens a gui menu that lists all particles that are supported by your server version.

## Toggle Particles
> `/h toggle`  
> permission: `particlehats.command.toggle`
>
> Toggles any particles you have equipped on / off

###### [Content ▲](#content)

## Toggle Particles Extended
> `/h toggle [player]`  
> permission: `particlehats.command.toggle_other`
>
> Toggle the target players equipped particles on / off

## Clear Command
> `/h clear`  
> permission: `particlehats.command.clear`
>
> Disables all active particles the player has equipped (Similar to /h toggle, but you can't toggle them back on)

###### [Content ▲](#content)

## Clear Command Extended
> `/h toggle [player]`  
> permission: `particlehats.command.clear_other`
>
> Disables all active particles for the target player

## Set Particle
> `/h set [player] [particle] [type] [location] [speed] [animated] [frequency]`  
> permission: `particlehats.command.set`
>
> @player: The player that will receive a new particle  
> @type: The [type](Types) of particle to set  
> @location: The location to set relative to the player  
> @*speed: The speed of the particle (Some particles will have random colors at speed:1)  
> @*animated: (true or false) Some particle types support animations  
> @*frequency: Set how often this particle is displayed (default is 2 ticks)  
>
> Creates a new particle with all the above properties and assigns it to the target player.  
>
> \* = Optional arguments. The command will work as intended without them. If you choose to add them they need to be in order as above.

###### [Content ▲](#content)

## Create Menu
> `/h create [menu name]`  
> permission: `particlehats.command.create`
>
> Creates a new menu and opens the menu editor for editing

## Edit Menu
> `/h edit [menu name]`  
> permission: `particlehats.command.edit`: Gives the player permission to edit every menu  
> permission: `particlehats.command.edit.[*menu name]`: Gives the player permission to only edit this menu
>
> Opens the menu editor for this menu
>
> \* When giving players the permission to edit specific menus make sure to include .yml in your permission. Example: `particlehats.command.edit.vip.yml`

###### [Content ▲](#content)

## Open Menu
> `/h open [menu name]` or `[page number]`  
> permission: `particlehats.command.open`: Gives the player permission to open every menu  
> permission: `particlehats.command.open.[*menu name]`: Gives the player permission to only open this menu
>
> Opens this menu normally (Similar to `/h`)
>
> \* When giving players the permission to open specific menus make sure to include .yml in your permission. Example: `particlehats.command.open.vip.yml`

### /h open [player] [menu name] or [page number]
```
@player - The player that will open the menu
@menu name - The name of the menu you wish to open
@page number - The page this menu is on
```
Opens the menu at the given position for the player