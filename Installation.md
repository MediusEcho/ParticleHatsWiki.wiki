## First time installing
1. Download the latest version [[here|https://github.com/MediusEcho/ParticleHatsWiki/releases]].
2. Place `ParticleHats.jar` into your `plugins` directory.
3. Stop & start your server. The default configuration files will be created.

__Yaml Database__
1. Yaml is the default database type when first installing. If you want to keep using it you're good to go.

__MySQL Database__
1. Stop your server.
2. Navigate to `plugins/ParticleHats/config.yml`
3. Configure your database properties.
4. Create the database `ParticleHats`, or use your own database name. Just make sure the `database` property in `config.yml` matches the database you create.
5. Create a unique user with privilege to modify your ParticleHats database.
6. You can configure additional properties that will be included when connecting to the database, by default `?useSSL=false` is included.
7. Start your server. Your database type will default to yaml if there are any issues connecting to the MySQL database.

## Updating from an older version
1. Download the latest version [[here|https://github.com/MediusEcho/ParticleHatsWiki/releases]].
2. Stop your server.
3. Navigate to `plugins/ParticleHats/` and rename `config.yml` to something like `config_backup.yml`
4. Start your server. A new `config.yml` will be created with a new layout that is not compatible with your current config file.
5. Transfer your existing config values over to the new `config.yml`
6. If you want to continue using the yaml database, you can use `/h reload` to load your updated config values.
7. If you want to switch to MySQL follow the steps above under __MySQL Database__

## Requirements
- Java 8

## Compatibility

__Versions__
- 1.8.x
- 1.9.x
- 1.10.x
- 1.11.x
- 1.12.x
- 1.13.x
- 1.14.x  
  
__Not Working__
* 1.7.10: While there are no errors when using this plugin on 1.7.10. Particles do not render.

__MySQL__
* `1.8` through `1.11` is compatible with MySQL community server 5.7.6, version 8.0 does not work
* `1.12` through `1.14+` is compatible with MySQL community server 5.7.6+