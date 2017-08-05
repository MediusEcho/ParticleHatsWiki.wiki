## Equipping a particle
> action: `equip`
>
> Equips the particle for this player.

## Toggling on/off
> action: `toggle`
>
> Toggles the players particles on/off.

## Opening the next page
> action: `next_page`
>
> Opens the next page in the menu. Follows the order set in "menu_index.yml".

## Opening the previous page
> action: `prev_page`
>
> Opens the previous page in the menu. Follows the order set in "menu_index.yml".

## Closing the menu
> action: `close`
>
> Closes the menu.

## Do Nothing
> action: `dummy`
>
> Does nothing. Can be used when you wish to display information.

## Purchase a new particle
> action: `purchase`
>
>This action should only be used inside `menu_index.yml`.  
Used when the player tries to equip a particle they have not yet purchased, a separate purchase menu will open

## Override
> action: `override`
>
> This action will equip the particle ignoring any permission.

## Clear your active particles
> action: `clear`
>
> Clears all active particles from the player.
***
## Execute a command
> action: `command`  
> command: `h help` (example)
>
> Makes the player execute your custom command
Allows you to create menus that link to other plugin menus