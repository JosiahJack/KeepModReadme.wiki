The enemies of Quake, commonly referred to as monsters, are many and varied.  Keep contains support for over 130 different enemies.  Many have alternate skins or upgraded versions such as the ogre family, death knight brigade, grunts, and enforcers.  Here, all attributes and options for how to use enemies in the Keep mod are listed and explained.  I use the term _attribute_ to describe both `key|value` pairs and spawn flag options (technically `spawnflags` is itself a `key` with a `value`).  All enemies can be placed as-is without setting or changing any attributes, including bosses.  Most other mods require special setups for their bosses but Keep allows any enemy to be used as if it were a normal monster; special boss setups are still supported.

# Common Attributes
All enemies have certain attributes in common.  All enemies start with `monster_` in their entity's classname.

#### `spawnflags`
This value is a decimal value used as on/off bits.  Each bit indicates whether to use or don't use a certain option.  The sum of the decimal values is the resultant `value` of the `key` called `spawnflags` (Recall that Quake uses `key|value` pairs on all entities (what Quake calls an object) to specify data about that entity, for instance `targetname|hello` gives that entity the name of "hello"). 
* 1 : Ambush
* 2 (Special option, see specific enemy's use)
* 4

# Example Monster