[<- Back to Snapshot Features](Snapshot-Features)

4.0 Lets you add your own custom types for use when editing menus.  
By default, 4.0 comes with two example types to help you create your own. We'll take a look at one of them.

***
![Vampire Wings](https://i.imgur.com/BQKxajW.png)
> Note: This image is scaled up 2000%, Don't try to load this into your plugin.
***

Let's start by listing some useful properties.
> * Images can be any size
> * The color (255, 0, 255) is ignored when loading.
> * Each pixel will be a particle.
> * When displayed, images are centered based on their size.
> * Pixel color will be applied when using the Redstone particle.
> * White pixel colors can be changed in-game when using the Redstone particle.


`When displayed, images are centered based on their size.`  
You'll notice that the image above has a lot of empty space. That's because we need to have the image centered on the players back.


