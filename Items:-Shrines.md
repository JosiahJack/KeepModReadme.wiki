The inhabitants of the world of Quake are not altogether unreligious.  There is a plenary collection of deities and household teraphim.  Travelers may choose to pay their respects by lighting a candle and thus receive a blessing.  It is important to distinguish between _teraphim_, who serve as physical representatives of deities and _idols_, who are treated as deities of themselves.  However, one may alternatively disregard such lesser deities and distinctions entirely and pay respects to a higher deity by counting these shrines as unholy, desecrating them by smashing them to receive an alternative blessing from an elder god.  What one does must be considered carefully, even atheistically ignoring shrines may have consequences.

**Respects** are paid simply by walking up to a shrine's table structure.  The candle(s) will be lit by trigger.

**Desecration** is performed by destroying the shrine table.  Desecration after Respects will remove the respect blessing and may possibly be met with even stronger consequences.

Blessings are only granted for that level.

All shrines must have at least one candle placed mostly centered on a 32 high table structure with a thin `trigger_once` that is sized 8x32x32, with the trigger thinnest at the table front, touching the table, trigger top surface flush with tabletop, and trigger centered with the table.  The `trigger_once` must target an `info_shrine` with a respect type, while the table shall be a `func_breakable` that targets an `info_shrine` with a desecrate type set. Shrine theming should be consistent with the guide below; arrangement, details, and shape at mapper discretion.  Use of a shrine prefab as-is is fine, though message should be changed.

`info_shrine` should be placed above the table, ideally in a place that makes sense as a point from which aura effects emanate.  This is the center of the aura, so place accordingly.

Shrines have a god associated with them that a mapper specifies with `message`. 
When blessed, the centerprint displayed will use message like so:

`god of type Shrine has
blessed you with blessing`

Or

`god of type Shrine has lost
influence, gain blessing`

Example (made up) if `message` is `Elbereth`:

`Elbereth of Earth Shrine has
blessed you with Elven Sight`

Or

`Elbereth of Earth Shrine has
lost influence, gain Elves Bane`

Blessings are always the same according to below, but the response to actions is map specific based on the `target` set on the `info_shrine`.  Best practice is for desecration to target delay spawned monsters who have `nomonstercount` of 1 so that shrines who aren't desecrated still show all monsters have been killed.

|Shrine Type|Rune Sign|Respect Blessing|Desecration Blessing|Theme Requirements|Recommended Decorations|
|---|---|---|---|---|---|
|Earth|Green|Become as stone, grants aura that rapidly provides armor to nearby players and player followers and removes poison buffs, 1 armor per every 0.3 secs.  Prevents and removes curse buffs.  Reduces damage from slime and poison attacks by 75%.|Gives full red armor and map lasting environmental protection against slime and poison.  Aura lost.|Dirt and stone|Wood crates, barrels, mushrooms, slime|
|Water|Blue|Grants aura that recharges shells 1 per 0.5secs.  Prevents and removes fire buffs.  Reduces damage from fire and lava attacks by 75%.|Grants speed swimming (same effect as wetsuit) for duration of map.  Refills shells to max and increases max shells by 100.  Drowning damage reduced by 50% and fall damage reduced to zero for duration of map.  Aura lost.|Grass and stone, must have pool|Vines, drips, pots|
|Air|White|Inhale deeply.  Grants aura of breath allowing indefinite underwater swimming, aura recharges nails ammo 1 per 0.5secs.|Refills nails to max and increases max nails by 100.  Grants breath healing after resurfacing for any lost health due to drowning that lasts for duration of map.  Increase jump count by 1. Aura lost.|Wood|Incense smoke, bowls|
|Fire|Lit Red|Grants aura that recharges lava nails, rockets, and multi-rockets 1 per 0.5 secs, reduces ice and cold creature (e.g. snowmen) damage by 75%.|Refills lava nails, rockets, and multi-rockets to max ammo.  Boosts rocket and multi-rocket max ammo by 50, and boosts lava-nails max ammo by 100.|Metal, lava pool|flames and braziers, but not on table structure|
|Blood|Dark Red|Blood of ancients courses through you. Rapid healing aura. Heals nearby players and player followers 1 health every 0.3 secs. 
Recharges bloodcrystals ammo 1 oer 0.5secs.  Prevents and removes bleeding buffs.|Grants maximum overhealth of 250, rots down like megahealth.  Refills bloodcrystals ammo to max. Aura lost.|City floor and bricks, blood trough|Spikes and gibs|
|Spirit|Purple|Holy blessings poured forth.  Aura granted that recharges all mana rapidly, 1 per 0.2 secs for wand mana and elemental mana ammo.  Angelic protection, all damage taken reduced by 50% within aura.|25% damage reduction for map duration|Marble, stainglass, purple pool|purple smoke, magic glitter, bubbles|

.

### `info_shrine`
Grants blessing when used and runs targets.
#### shrinetype
* **Type:** integer
* **If Set:** Choice between 0 through 11, Earth, Water, Air, Fire, Blood, Spirit, Earth Desecrate, Water Desecrate, Air Desecrate, Fire Desecrate, Blood Desecrate, and Spirit Desecrate.  This changes the blessing granted according to the chart here.
* **If Left Blank:** Defaults to Earth type.

#### distance
* **Type:** float
* **If Set:** Specifies override distance for aura effects, magic sparkles will shoot at the player to form a sort of beam.  Only affects blessings that have an aura.
* **If Left Blank:** Defaults to 384.

#### message
* **Type:** string
* **If Set:** Specifies god name.
* **If Left Blank:** Defaults to `unknown god`.