### Config file for organizing groups

groups.yml allows you to specify how menus are handled for players.  
Each group has a `default_menu` that you can assign, anytime a player uses /h it will open the menu that is assigned to their group

Example Config
```
default:
  default_menu: particles_menu.yml
builder:
  default_menu: builder_menu.yml
vip:
  default_menu: vip_menu.yml
```
> If `player1` belonged to the group `builder`, then they would open `builder_menu.yml` when they used /h

### Setup
Players can have multiple groups assigned to them, however, only the last group they belong to will be used.  
When setting up groups.yml make sure the groups are listed from lowest priority to highest

#### Do:
```
default:
  ...
member:
  ...
builder:
  ...
vip:
  ...
```

#### Don't:
```
vip:
  ...
builder:
  ...
member:
  ...
default:
  ...
```
