## First time installing
1. Download the latest version [[here|https://www.spigotmc.org/resources/particlehats.1007/]]
2. Place `ParticleHats.jar` into your `plugins` directory.
3. Stop & start your server. The default configuration files will be created.

__Yaml Database__
1. Yaml is the default database type when first installing. If you want to keep using it you're good to go.

__MySQL Database__
1. Stop your server.
2. Navigate to `plugins/ParticleHats/config.yml`.
3. Configure your database properties.
4. Create the database `ParticleHats`, or use your own database name. Just make sure the `database` property in `config.yml` matches the database you create
5. You can configure additional properties that will be included when connecting to the database, by default `?useSSL=false` is included
6. Start your server. Your database type will default to yaml if there are any issues connecting to the MySQL database

## Updating from an older version
1. Stop your server
2. If you are updating from `3.7.5` or lower then it is recommended that you rename your existing `config.yml` file to something like `config_backup.yml`. version 4.0+ use a different `config.yml` layout that is not compatible with older config files. Once the new `config.yml` has been created, you can transfer your previous `config.yml` values into the new file

## Requirements
- Java 8

## Compatibility
- 1.8.x
- 1.9.x
- 1.10.x
- 1.11.x
- 1.12.x
- 1.13.x
- 1.14.x  
  
__Not Working__
* 1.7.10: While there are no errors when using this plugin on 1.7.10. Particles do not render.