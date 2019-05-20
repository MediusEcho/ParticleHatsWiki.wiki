## Content
> * [Menu Item](#menu-item)
> * [Icons](#icons)
> * [Labels](#labels)
> * [Custom Equip Message](#custom-equip-message)
> * [Description](#description)
> * [Permission Description](#permission-description)
> * [Permission](#permission)
> * [Permission Denied Message](#permission-denied)
> * [Actions](#actions)
> *
> *
> *

## Menu item
> ```
> id: DIAMOND_SWORD  
> damage-value: 0
> name: &eHello World
> ```
>
> This defines the item that will appear in your menu

## Icons
> ```
> icons:
> - WOODEN_SWORD:0
> - IRON_SWORD: 0
> - GOLDEN_SWORD:0
> ```
>
> You can define a list of items that will be displayed in your menu. These items will be displayed according to your particles [display mode](#display-mode)  
> The [menu item](#menu-item) defined above will also be included in this list when the particle is loaded

## Labels
> `label: cool_sword`
>
> Labels let you define a unique identifier for this particle  
> You can use labels in `/h set <label> <player>` to quickly equip this particle

## Custom Equip Message
> `equip-message: "oooh, shiny"`
>
> [[default_messages.yml|https://github.com/MediusEcho/ParticleHatsWiki/wiki/default_messages.yml]] contains a global equip message that players will see, but you can define your own for each particle  
> Anytime the player uses this particle they'll see a custom equip message

## Description
> ```
> description:
> - "&aHere is some text"
> - "&aHere is even more text"
> ```
>
> Give your particles a description. Players will see this when they move their mouse over the item

## Permission Description
> ```
> permission-description:
> - "&cSorry, but only &eVIP &ccan use this"
> ```
>
> Add a description for players that don't have permission to use this particle

## Permission
> `permission: vip`
>
> Here you can define a unique permission value for this particle. You don't need to include `particlehats.particle.`, that is automatically added  
> To use this value, just give your players the permission: `particlehats.particle.vip`

## Permission Denied
> `permission-denied: "&cOnly &eVIP &ccan use this"`
>
> [[default_messages.yml|https://github.com/MediusEcho/ParticleHatsWiki/wiki/default_messages.yml]] contains a global no permission message, but you can define a unique message that players will see when they try to use this particle

## Actions
> ```
> action:
>   left-click:
>     id: equip
>   right-click:
>     id: mimic
> ```
>
> You can define a left & right click action. Actions tell the plugin what to do next.  
> Some [[actions|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Actions]] will need an additional argument to work correctly, like so:
> ```
> action:
>   left-click:
>     id: open_menu
>     argument: differentMenu.yml
> ```

## Display Mode
> ```
> display-mode: display_in_order
> icon-update-frequency: 2
> ```
>
> The [[display mode|https://github.com/MediusEcho/ParticleHatsWiki/wiki/DisplayMode]] Lets you define how items are displayed in menus. If you have more than one item to display, the `icon-update-frequency` will determine how frequently items will be swapped

## Sound
> ```
> sound:
>   id: UI_BUTTON_CLICK
>   volume: 1.0
>   pitch: 1.0
> ```
>
> Define a custom sound this particle will make when a player clicks on it

## Potions
> ```
> potion:
>   id: SPEED
>   strength: 1
> ```
>
> A potion effect will be given to this player when they have the particle equipped