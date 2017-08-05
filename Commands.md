## Content
> * [Base Command](#main-command)
> * [Help Command](#help)
> * [Reload Command](#reload)
> * [List Command](#supported-particles)
> * [Toggle Command](#toggle-particles)
> * [Clear Command](#clear-command)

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

## Clear Command Extended
> `/h toggle [player]`
> permission: `particlehats.command.clear_other`
>
> Disables all active particles for the target player



***
### /h set [player] [particle] [type] [location] [speed] [animated] [frequency]
```
@player - The player you are setting  
@particle - The name of the particle you wish to set  
@type - The type of particle you wish to use #Link  
@location - The location this particle will be displayed relative to the player 
@speed - Sets the speed of this particle. Some particles will have random colors with a speed of 1
@animated - Some types will have animations that you can enable usage is (true | false)
@frequency - Set how often this particle is displayed. Default value can be set in config.yml
``` 
Creates a new particle with the 3 properties above and assigns it to the player.  
\* speed, animated, & frequency are optional arguments. The command will work as intended if you don't include them. If you choose to include those arguments, they need to be added as seen above
***
### /h create [menu name]
```
@menu name - The name of the new menu you are creating  
```
Creates a new menu and opens it in the menu editor.
***
### /h edit [menu name]
```
@menu name - The name of the menu you wish to start editing
```
Opens the menu editor for the menu you choose
***
### /h open [menu name] or [page number]
```
@menu name - The name of the menu you wish to open
@page number - The page this menu is on
```
Opens the menu at the given position
***
### /h open [player] [menu name] or [page number]
```
@player - The player that will open the menu
@menu name - The name of the menu you wish to open
@page number - The page this menu is on
```
Opens the menu at the given position for the player