Each item that you display in your menus gui will have several values that you can change to your liking

### id [String]
@String - The name of the Material
This is the id of the item you wish to display in your menu.
You can find the id of an item by enabling the tooltips (F3 + H)
***
### damage-value [Integer]
Some items will have a difference appearance when damaged (ie: dyes, wool, clay)
***
### name [String]
This will be the name that appears when a player hovers over the item in the menu.
***
### description [List]
This will add a description to the particle.
***
### permission [String]
Particles will have a permission of "particlehats.particle.all" by default. This tag will override that permission.
You only need to set the last part of the permission here, so if the permission was "particlehats.particle.vip" then you would only need to set the permission as "vip".
***
### no-permission [String]
@String - A message that will be displayed
This sets the message a player receives if they don't have permission to equip this hat. If this tag is left blank then the message in "messages.yml" will be used instead.
***
### no-permission-lore [List]
Adds a description to each particle if the player does not have permission to use it.
***
### particle [String]
@String - The name of the particle you want to use. 
Sets which particle will be displayed
***
### [type](https://github.com/MediusEcho/ParticleHatsWiki/wiki/Types) [String]
Sets which type will be displayed
***
### location [String]
@"Head" - Displays particles around the players head.  
@"Waist" - Displays particles around the players waist.  
@"Feet" - Displays particles around the players feet.  
Sets where each particle should be displayed.
***
### offset [Double]

TODO: Finish this wiki