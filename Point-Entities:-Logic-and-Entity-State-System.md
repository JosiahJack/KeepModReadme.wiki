There are various invisible entities that control different aspects of the game and handle triggering and using the functions of other entities.  These are useful in many situations and allow for a large amount of flexibility in setups and creating special events, large and small.

# General Logic Entities

#### `info_player_start`
Starting point for the player in single player games.  Also used as one of the spawn points for coop.  Placing more than one will create a warning, should only ever be 1, which is why we have...

#### `info_player_startdev`
Forced to use and only used as starting point if `developer` is 1.  Useful for immediately starting in area of the map for testing without having to noclip over there.

#### `info_player_start2`
Starting point for the player in single player games, but only used if the player had all 4 runes in the previous map.  Also used as one of the spawn points for coop if all 4 runes were had in the previous map.

#### `info_player_coop`
Starting point for coop players.  Coop players will start here first, if present, before picking the `info_player_start`.

#### `info_player_coop2`
Starting point for coop players.  Coop players will start here first, if present, before picking the `info_player_start`.

#### `trigger_relay`

# Entity State System
When the Arcane Dimensions mod came out, it introduced a novel idea for handling the enabling and disabling of various entities, including triggers.  Quoting its description here:

`When Quake first came out there were strict limitations on how many entities
could exist and be active at the same time. The quick fix solution to this
problem was to use the ``killtarget`` key so that entities could be removed. 
This was a very powerful feature with very few restrictions on what it 
could affect or destroy at the same time.`

`The idea of the entity state system is to create a way to safely switch
entities on, off or have then temporarily disabled. This will help prevent
situations where entity chains are broken or strange errors occur because
the touch function does not have an entity anymore.`

`The entity state is a new key on entities which is designed to work in a
passive mode until it is activated. All the entities listed below have a
default value so that any existing map will still work as before.`

`There are two methods for changing the entity state and the first method
is an extra key on ``trigger`` entities (_once, _multi, _relay etc)`
  
`The second method is via a brand new set of entities which can affect 
multiple targets at once and are much easier (visually) to see what is
going on because most editors draw target lines.`

## Entity State Information Table
|Estate Action|Estate Condition Result|Description of Action|Description of State|
|---|---|---|---|
|Disable|DISABLED|Puts entity into DISABLED state.|Blocks any targeted ability or entity functionality and turns off any visual aids like animated textures.|
|Turn Off|OFF|Puts into OFF state|Block all of the designed functionality and hide the entity entirely from interaction with the player.|
|Enable|ON|Puts into ON state|(Default) Allows the entity to work as designed, be targeted and physically exist as per its setup|
