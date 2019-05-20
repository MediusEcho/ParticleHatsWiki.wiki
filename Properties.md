## Content
> * [Menu Item](#menu-item)
> * [Icons](#icons)
> * [Labels](#labels)
> * [Tags](#tags)
> * [Custom Equip Message](#custom-equip-message)
> * [Description](#description)
> * [Permission Description](#permission-description)
> * [Permission](#permission)
> * [Permission Denied Message](#permission-denied)
> * [Actions](#actions)
> * [Display Mode](#display-mode)
> * [Sound](#sound)
> * [Potion Effects](#potions)
> * [Type](#type)
> * [Location](#location)
> * [Mode](#mode)
> * [Animated](#animated)
> * [Duration](#duration)
> * [Price](#price)
> * [Speed](#speed)
> * [Count](#count)
> * [Scale](#scale)
> * [Offset](#offset)
> * [Random Offset](#random-offsets)
> * [Angle](#angle)
> * [Update Frequency](#update-frequency)
> * [Tracking Method](#tracking-method)
> * [Particles](#particles)
> * [Nodes](#nodes)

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
> You can use labels in `/h set [player] [label]` to quickly equip this particle

## Tags
> ```
> tags:
> - arrows
> ```
>
> Mainly used for debugging, but useful for testing out new features. 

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
> Give your particles a description. Players will see this when they move their mouse over the [item](#menu-item)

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

## Type
> Normal Type  
> `type: halo`
>
> Custom Type  
> ```
> type:
>   id: custom
>   name: butterfly_wings_colorable
> ```
>
> The [[particle type|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Types]] that will be used when displaying particles

## Location
> `location: head`
>
> Supported values are  
> * head
> * chest
> * feet
>
> A starting position for your particle, you can fine-tune it by adjusting it's [offset](#offset)

## Mode
> `mode: active`
>
> [[Modes|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Modes]] determine when particles are displayed

## Animated
> `animated: true`
>
> Some [[types|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Types]] can be toggled between static & animated

## Duration
> `duration: 200`
>
> If you have given this particle the [[Demo|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Actions#demo]] action then you can define how long this hat will stay equipped

## Price
> `price: 10`
>
> If you have an economy enabled in [[config.yml|https://github.com/MediusEcho/ParticleHatsWiki/wiki/config.yml]], you can define the price of particles

## Speed
> `speed: 0`
>
> Defines how fast particles are moving

## Count
> `count: 1`
>
> Define how many particles are displayed in each pass.

## Scale
> `scale: 1.0`
>
> Want to make a [[type|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Type]] smaller? change it's scale

## Offset
> ```
> offset:
>   x: 0
>   y: 0
>   z: 0
> ```
>
> Granular control of where your particle is displayed, offset is relative to your [Location](#location)

## Random Offset
> ```
> random-offset
>   x: 0
>   y: 0
>   z: 0
> ```
>
> After using `offset`, a random offset will be applied to the particle

## Angle
> ```
> angle:
>   x: 0
>   y: 0
>   z: 0
> ```
>
> Tweak the angle your particle's [[type|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Type]]

## Update Frequency
> `update-frequency: 2`
>
> Define how often this particle is displayed. Particles are checked 20 times a second (every server tick), an `update-frequency` of 2 means this particle will be checked every other tick

## Tracking Method
> `tracking: track_nothing`
>
> Some types, such as the [[Cape|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Types#cape]], are designed to display relative to the players direction. others support multiple [[tracking methods|https://github.com/MediusEcho/ParticleHatsWiki/wiki/TrackingMethods]]

## Particles
> ```
> particles:
>   '1':
>     particle: SWEEP_ATTACK
> ```
>
> Here you can define what particle to display, depending on the [[type|https://github.com/MediusEcho/ParticleHatsWiki/wiki/Type]] picked, you can have multiple particles defined here  
> Some particles will need additional information to work correctly  
> Color Data
> ```
> particles:
>   '1':
>     particle: REDSTONE
>     color:
>       r: 255
>       g: 255
>       b: 255
>     # Size of the REDSTONE particle, only available on 1.13+ servers
>     size: 1.0
> ```
>
> Block Data
> ```
> particles:
>   '1':
>     particle: FALLING_DUST
>     block-data: BLUE_WOOL
> ```
>
> Item Data
> ```
> particles:
>   '1':
>     particle: ITEM_CRACK
>     item-data: APPLE
> ```
>
> Item Stack Data
> ```
> particles:
>   '1':
>     particle: ITEMSTACK
>     items:
>     - DIAMOND
>     - GOLD_INGOT
>     # How long items stay spawned in the world in ticks (20 = 1 second)
>     item-duration: 20
>     item-gravity: true
>     item-velocity:
>       x: 0
>       y: 0
>       z: 0
> ```

## Nodes
> ```
> nodes:
>   '1':
>     # All properties above
>   '2':
>     # All properties above
> ```
> 
> Nodes are secondary particles displayed along side the main particle. You can create up to 28 additional nodes. Each node is essentially it's own particle, they support all the properties listed above