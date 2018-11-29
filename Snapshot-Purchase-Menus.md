
If you opted to use an Economy with this plugin, you'll probably want to create your own unique purchase menu.  
Purchase Menus are slightly different from normal menus. You can edit them in-game the same way, but they require three specific actions in order for them to be valid.  

> * `purchase_confirm`
> * `purchase_deny`
> * `purchase_item`

Purchase menus are not meant to be opened through commands, or from the `open_menu` action. They're opened automatically when certain conditions are met.

Conditions:
> * Player has not purchased this hat yet.
> * Player has enough currency to purchase this hat.  

If these conditions aren't met the player will be shown the Insufficient Funds message.

#### Purchase Confirm
> Simple confirms that the player does want to purchase the specific hat

#### Purchase Deny
> Returns the player to their previous menu cancelling the purchase

#### Purchase Item
> This action doesn't do anything. It acts as a template for your menu design. When a purchase menu is opened, this item will be replaced with the hat the player is trying to purchase. Letting them know that they're trying to purchase that specific hat and not something else.