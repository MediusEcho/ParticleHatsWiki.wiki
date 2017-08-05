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

### permission [String]
Particles will have a permission of "particlehats.particle.all" by default. This tag will override that permission.
You only need to set the last part of the permission here, so if the permission was "particlehats.particle.vip" then you would only need to set the permission as "vip".
```
permission: 'vip'
```
***
### no-permission [String]
@String - A message that will be displayed  
This sets the message a player receives if they don't have permission to equip this hat. If this tag is left blank then the message in "messages.yml" will be used instead.
```
no-permission: '&4This particle is reserved for vip'
```
***
### no-permission-lore [List]
Adds a description to each particle if the player does not have permission to use it.
```
no-permission-lore:
- 'Here is a big block of'
- 'text explaining why you'
- 'cannot use this particle'
```
***
### particle [String]
@String - The name of the particle you want to use. 
Sets which particle will be displayed
```
particle: reddust
```
***
### [type](https://github.com/MediusEcho/ParticleHatsWiki/wiki/Types) [String]
Sets which type will be displayed
```
type: Halo
```
***
### location [String]
@"Head" - Displays particles around the players head.  
@"Waist" - Displays particles around the players waist.  
@"Feet" - Displays particles around the players feet.  
Sets where each particle should be displayed.
```
location: Head
```
***
### offset [Double]
@Double - Change how high or low particles are displayed relative to their location.
Allows for finer control of where particles are displayed.
```
offset: 0.0
```
***
### speed [Integer]
Sets how fast particles move. Some particles will display random colors with a speed of 1.
```
speed: 0
```
***
### Count [Integer]
Sets how many particles are displayed each tick for this particle
```
count: 1
```
***
### Color [r, g, b]
@r - The red color value  
@g - The green color value  
@b - The blue color value  
Sets the color of this particle. Only certain particles will allow custom colors. Each particle that supports color will say so in /h list.

```
color:
  r: 255
  g: 255
  b: 255
```
***
### price [Integer]
Sets how much this particle will cost. Only works if Vault or Experience are enabled in the config.
```
price: 100
```
***
### [action](https://github.com/MediusEcho/ParticleHatsWiki/wiki/Actions) [String]
@String - The action this particle will execute
Sets what kind of action this particle will execute.
```
action: Equip
```
***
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