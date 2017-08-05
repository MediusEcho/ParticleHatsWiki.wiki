Each item that you display in your menus gui will have several values that you can change to your liking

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

## Permission Denied Description
> ```
> no-permission-lore:  
> - "&cThis particle is for vip only"
> ```
> Adds a description to the end of the existing description if this player does not have permission for this particle.

## Particle Types
> `type: halo`
>
> Set which [type](Types) of effect to display for this particle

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
> `offset: 0.0`
>
> Fine tune where your particles are displayed relative to their location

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

## Particle Color
> ```
> color:  
> r: 255  
> g: 255  
> b: 255
> ```
> For the few particles that support color you can adjust their r, g, & b values to create any color combination. If you use `/h list`, particles that support color will let you know.

## Particle Price
> `price: 10`
>
> If you have opted to use an economy with this plugin, you can set how much this particle will cost to purchase.

## Particle Action
> `action: equip`
>
> When players click on a particle, the particles action will execute. Depending on what you set, a wide range of actions can occur. By default `equip` is set.  
> [Here](Actions) is a list of actions you can select from.

### [mode](https://github.com/MediusEcho/ParticleHatsWiki/wiki/Modes) [String]
Sets when this particle should be displayed.
```
mode: Active
```
***
### block-data [String, Integer]
@String - The name of the material  
@Integer - The damage-value of the material
Sets the block-data that will be displayed. Only support a few particles. Each particle that supports block-data will say so in /h list.
```
block-data:
  id: STONE (the id, or name, of the item you want to use)
  damage-value: 0
```
### animated [Boolean]
Sets whether or not this particles type is animated.
```
animated: true
```
***
### command [String]
@String - The command the player will execute  
Sets which command you want the player to execute.
```
command: 'h help'
```
### node
Nodes are secondary particles that can be set the same way as above. Each node can also contain a node. So there is an endless amount of particles that can be configured. Each node takes the same tags stated above.