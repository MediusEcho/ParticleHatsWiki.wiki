Each item that you display in your menus gui will have several values that you can change to your liking
## Content
> * [ID](#particle-id)
> * [Damage Value](#damage-value)
> * [Particles](#particles)
> * [Display Name](#display-name)
> * [Descriptions](#particle-description)
> * [Permissions](#permission)
> * [Permission Denied](#permission-denied)
> * [Permission Description](#permission-denied-description)
> * [Types](#particle-types)
> * [Locations](#particle-location)
> * [Offset](#particle-offset)
> * [Speed](#particle-speed)
> * [Count](#particle-count)
> * [Colors](#particle-color)
> * [Price](#particle-price)
> * [Actions](#particle-action)
> * [Modes](#particle-mode)
> * [Block Data](#block-data)
> * [Animations](#animations)
> * [Command](#command)
> * [Tracking](#tracking)
> * [Nodes](#nodes)

## Particle ID
> `id: REDSTONE`
>
> Set which item will be displayed in your menu.  
> Defaults to `STONE` is left blank

## Damage Value
> `damage-value: 0`
>
> Some items like wool have different colors for their damage-values. Changing this will change your items appearance

## Particles
> `particle: reddust`
>
> Set which [particle](Particles) you would like to display.

## Display Name
> `name: "&6Super Awesome Redstone Particle"`
>
> Sets the name of the item players will see when they hover over the item.

## Particle Description
> ```
> description:  
> - "&7Text here"  
> - "&7Even more text here"
> ```
> Gives this particle a description that will display under their display name

###### [Content ▲](#content)

## Permission
> `permission: vip`
>
> Give this particle a specific permission. Defaults to `all` is nothing is set  
> [more info](Permissions#specific-particles)

## Permission Denied
> `no-permission: "&cYou don't have permission to use this particle"`
>
> Sends this message to the player equipping the particle if they don't have permission.  
> Defaults to the message in `messages.yml` if left blank.

###### [Content ▲](#content)

## Permission Denied Description
> ```
> no-permission-lore:  
> - "&4You don't have permission for this hat"
> ```
> Adds a description to the end of the existing description if this player does not have permission for this particle.

## Particle Types
> `type: halo`
>
> Set which [type](Types) of effect to display for this particle

###### [Content ▲](#content)

## Particle Location
> `location: head`
>
> Supported Locations:  
> - Head  
> - Waist  
> - Feet  
> These locations are all affected by the particles [offset](#particle-offset) as well.
>
> Set where this particle will display around the player.

## Particle Offset
> ```
> offset:  
>   x: 0.0  
>   y: 0.0  
>   z: 0.0
> ```
>
> Fine tune where your particles are displayed relative to their location

###### [Content ▲](#content)

## Particle Speed
> `speed: 0`
>
> Change how fast your particle behaves.  
> Some particles change color with a speed of 1, others just go crazy.  
> Use with caution.

## Particle Count
> `count: 1`
>
> By default only 1 particle is displayed at a time. This is usually fine when the particle is displaying at 2 ticks. Sometimes you need more particles to display each tick, adjust this to your liking.

###### [Content ▲](#content)

## Particle Color
> ```
> color:  
>   r: 255  
>   g: 255  
>   b: 255
> ```
> For the few particles that support color you can adjust their r, g, & b values to create any color combination. If you use `/h list`, particles that support color will let you know.

## Particle Price
> `price: 10`
>
> If you have opted to use an economy with this plugin, you can set how much this particle will cost to purchase.

###### [Content ▲](#content)

## Particle Action
> `action: equip`
>
> When players click on a particle, the particles action will execute. Depending on what you set, a wide range of actions can occur. By default `equip` is set.  
> [Here](Actions) is a list of actions you can select from.

## Particle Mode
> `mode: active`
>
> Modes change how particles are displayed. The default mode `active` will always display the particle.  
> There are several [modes](Modes) to choose from.

###### [Content ▲](#content)

## Block Data
> ```
> block-data:  
> id: WOOL  
> damage-value: 0
> ```
>
> Some particles will display pieces of a block. You can specify which block they use.

## Animations
> `animated: true`
>
> Some [types](Types) will have custom animations. You can choose to use those animations, or display the particle all at once.

###### [Content ▲](#content)

## Command
> `command: "h help"`
>
> When you have set the particles [action](#particle-action) to `command`. You will need to provide a command to execute

## Tracking
> `tracking:` accepts the the following values: `Track_Nothing` `Track_Head_Movement` `Track_Body_Movement`
>
> Lets this particle know how it will display relative to the players movement

###### [Content ▲](#content)

## Nodes
> Nodes are secondary particles that will display alongside their parent particles.  
> You can create complex groups of particles using this tool.
>
> Nodes can even have their own nodes allowing you to create nested particles inside one item.  
> Example:
> ```
> items:  
>   "10":  
>     particle: reddust  
>     additional properties...  
>     node:  
>       particle: happyVillager  
>       additional properties...  
>       node:  
>         particle: angryVillager  
>         additional properties...