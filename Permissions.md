## Every Particle
> `particlehats.particle.all`  
> Gives the player permission for every particle / hat you create

## Specific Particles
> `particlehats.particle.[name]`  
> You have the option to give particles a unique permission when creating them. You can use this to give players
> permission for a specific particle.
>
> The permission `particlehats.particle.vip` can be used to give players permission to the example below:
> ```
> items:  
>   "10":
>     id: REDSTONE
>     particle: reddust
>     permission: vip
> ```
>
> Every particle has a `permission` tag assigned to them, if you do not specify this property it will default to `all`
>
> If you are having issues with permissions make sure `defaults.flags.permission` is set to `true` in [config.yml](config.yml)

## World Permission
> `particlehats.world.[world name]`  
> When you enable world restriction in `config.yml` only players with this permission can use particles in that world.
>
> Make sure `defaults.check_world_permission` is set to `true` in [config.yml](config.yml) before using this permission

## Commands:
> `particlehats.command.[command name]`  
> Gives the player permission to use this command
>
> [List of available commands](Commands)
