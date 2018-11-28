[<- Back to Snapshot Features](Snapshot-Features)

### Equip From Label
> `boolean -> equipFromLabel(UUID playerID, String label)`  
> `boolean -> equipFromLabel(UUID playerID, String label, boolean tellPlayer)`
>
> @playerID - The UUID of the player.
> @label - The label of the hat you want to equip.
> @tellPlayer - Let the player know you equipped their hat.
>
> @returns - True if the players hat was equipped successfully.

### Wearing a Hat
> `boolean -> isWearingHat(UUID playerID)`
>
> @playerID - The UUID of the player
>
> @returns - True if the player is wearing a hat.

### Toggle
> `void -> toggleHat(UUID playerID, boolean vanished)`  
> `void -> toggleHat(UUID playerID)`
>
> @playerID - The UUID of the player
> @vanished - Hat toggle status, (True to toggle off)

### Using the API
> Add ParticleHats.jar to your build path in your IDE of choice.  
> Use by referencing the HatAPI class.  
> ```
> HatAPI.isWearingHat(player.getUniqueId());
> ```