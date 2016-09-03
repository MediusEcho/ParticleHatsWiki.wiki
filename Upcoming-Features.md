This page will be reserved for upcoming changes and features.

***
```
Current Version: 3.0.2
Next Version: 3.1.0
```

##Fixes
```
- Fixed 'none' particle displaying explosions
```

##Changes
```
- Added new arguments for /h set
  - /h set <player> <particle> <type> <location> <speed>
  - /h set <player> <particle> <type> <location> <speed> <animated>
  - /h set <player> <particle> <type> <location> <speed> <animated> <frequency>
- Ability to change a particles update frequency separate from the default value in config.yml
  - This will allow players to have particles that animate faster/slower than others.
- Particle selection menu in menu editor will now tell you if a particle supports color/block-data
```

##Additions
```
- Added Inverse_Vortex effect. An inverted version of vortex.
- Added color selection menu for particles that support it.
- config.yml & messages.yml will now auto-update when new values are added.
```
***
##Work in Progress
These features are being worked on, but may not appear in the next update
```
- mysql support
- string input for various editor features (menu renaming, item description, etc)
```