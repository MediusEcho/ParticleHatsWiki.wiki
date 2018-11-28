[<- Back to Snapshot Features](Snapshot-Features)

4.0 Lets you define actions for Left/Right click independently.

### Equip
> action: `equip`
>
> This is the default action  
> Equips this particle and will continue to display until the player toggles, clears, or selects a new particle.

### Toggle
> action: `toggle`
>
> Allows the player to toggle their active particles on/off.

### Close
> action: `close`
>
> Closes the menu.

### Dummy
> action: `dummy`
>
> Does nothing when the player clicks.  
> Useful for when you want to show information to players.

### Override
> action: `override`
>
> Ignores any permissions, or currency the player lacks and equips this particle.  
> Useful if you want to setup a demo menu and not have permissions, or currency get in the way.

### Clear
> action: `clear`
>
> Clears the players active particles.

### Command
> action: `command`
>
> Makes the player execute a command

### Open Menu
>
> action: `open_menu`
>
> Opens a new menu for the player clicking. You can specify which menu during the menu editor session.
>
> action: `open_menu_permission`
>
> Same as `open_menu`, except that it makes sure the player has permission to open the menu.

### Mimic (Right Click Only)
> action: `mimic`
>
> This is the default action for Right Click.  
> Performs the left click action.

### Demo
> action: `demo`
>
> Equips the particle for a short duration of time.  
> Useful if you want to let players try out a particle before they purchase it.

### Purchase Actions
>
> action: `purchase_confirm`  
> action: `purchase_deny`  
> action: `purchase_item`  
>
> See [Purchase Menus](Snapshot-Purchase-Menus)