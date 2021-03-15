There are numerous configurable settings and keybinds specific to the Keep mod, with most deriving from Arcane Dimensions (AD)'s way of doing things.

# Settings
The various mod settings are specified in the `keep/quake.rc` file.  All of the MOD features can be changed before loading by editing this file in a text editor.

#### `temp1`
* **Type:** integer used as bitmask
* **Description:** Set by adding desired active values together.  Defaults to 132096 which is equal to 131072 + 1024 for particles on by default and disable projectile shotguns by default.  Specified in quake.rc like so:

`temp1 132096`

|Bit Value|Description|
|---|---|
|1|Unused|
|2|Unused|
|4|Unused|
|...|...|
|128|Unused|
|256|Turn OFF item offset (designed for new maps)|
|512|Turn ON sprite particles for any engine (default OFF)|
|1024|Turn ON particle system (default OFF)|
|2048|Turn OFF Dev Helpers (mark/arrows)|
|4096|Upgrade existing Axe, +75% dmg, gib zombies|
|8192|Upgrade SSG weapon pickups, +50% dmg, uses 3 shells|
|16384|Upgrade LG weapon pickups, Direct + Splashdamage|
|65536| Unused
|131072|Turn OFF Shotgun projectiles
|262144|Turn OFF Shotgun casings
|524288|Turn OFF Z aware monsters
|1048576|Turn OFF Enemy/player footsteps|
|2097152|Turn OFF AI path corner extra info|
|4194304|Turn OFF Monster liquid damage|

#### 

# Config
These files are used for specific engine confirguration and keybind settings:
* `keep/default.cfg`- Default Keybinds
* `keep/config.cfg` - Override keybinds.
* `keep/autoexec.cfg` (if present, manually user created) - Override Engine Console Commands

The default keybinds for Keep are in the `keep/default.cfg` file and are overriden by the user in-game.  The override is then automatically saved by the engine to `keep/config.cfg`.  You can modify this directly in any text editor, but please do not change default.cfg in case you need it as a backup.

These binds are specific to Keep, mostly for weapons:

|Bind Command|Description|
|---|---|
|"bind" "0" "impulse 77"|Cycle through weapons in weapon slot 0|
|"bind" "9" "impulse 9"|Cycle through weapons in weapon slot 9|
|"bind" "l" "impulse 59"|Toggle Power Shield powerup on and off, if collected.  Protects from damage by using cells ammo on impact|
|"bind" "k" "impulse 58"|Activate stored Quad powerup(Berserk Armor)|
|"bind" "j" "impulse 57"|Activate stored Invisibility powerup(Spirit Shroud)|
|"bind" "h" "impulse 56"|Activate stored Invulnerability powerup(Dragonhide Armor)|
|bind "e" "impulse 159"|Use key.  Used by purchase triggers|
|bind "b" "impulse 143"|Display coins collected in centerprint|
|bind "n" "impulse 144"|Display bones/gibs collected in centerprint (Versus mutliplayer only, and only for players on the monster team)|
|bind "g" "impulse 146"|Toggle flashlight on and off, if collected|