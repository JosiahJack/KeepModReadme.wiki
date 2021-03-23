There are numerous looped sound effects, called ambients.  Most of them are the same and simply change the default sound file that is played.  Alternatively, `ambient_custom_looping` can be used in place of any of these so long as you know what sound file to specify.

Some sounds are looping, others are non-looped sounds played via trigger.  Some ambients play non-looped sounds that get played at randomized intervals.  Certain specialized ambients will play multiple different randomly picked non-looped sounds at randomized intervals; these are typically named `ambient_custom_` at the beginning of their name, such as `ambient_custom_wind` or `ambient_custom_wood`.  These features are extremely popular and have many different various implementations in almost all mods.

# Standard Ambient Noises
These are simply static location, looping sound effects that play the same sound file over and over indefinitely.  These can have their volume and falloff adjusted at map start but cannot be changed once the level has finished starting.

All of the following entities in this table have these properties:
`spawnflags` - Set 8 Global to play this ambient sound everywhere all the time.  Not recommended unless for small maps in between larger levels.
`volume` - Set to a value from 0 to 1, 0 is silent, 1 is full volume and default.
`speed` - Set to one of the following to specify the falloff attenuation.  This affects the distance the sound will be heard.
> * 0: Plays everywhere (same as setting `spawnflags` 8 above)
> * 1: Default
> * 2: Idle (not as noticeable)
> * 3: Static (bit shorter)
> * 4: Quiet (small radius, still barely audible at longer distances but fades out quicker)

.

|Entity Name|Sound File Used|Description|
|---|---|---|
|ambient_comp_hum|||
|ambient_drain |||
|ambient_drip |||
|ambient_drone |||
|ambient_eerie |||
|ambient_factory |||
|ambient_fan_blowing |||
|ambient_flies |||
|ambient_flouro_buzz |||
|ambient_flys |||
|ambient_grinder |||
|ambient_highwind |||
|ambient_hum1 |||
|ambient_humming ||`spawnflags` 4 changes to Nehahra's sound effect that it used on its `ambient_humming` entities.  Provided for completeness.|
|ambient_lapping |||
|ambient_lapping2 |||
|ambient_lavagurg |||
|ambient_hevifals |||
|ambient_bublfals |||
|ambient_light_buzz |||
|ambient_machines |||
|ambient_nehum |||
|ambient_rain ||Change `count` to 0 for Rain Runoff (default), 1 for Steady Rain, or 2 for Heavy Rain|
|ambient_riftpower |||
|ambient_running_lava |||
|ambient_running_water |||
|ambient_rushing |||
|ambient_sizzle |||
|ambient_stargate_hum |||
|ambient_suck_wind |||
|ambient_swamp1 |||
|ambient_swamp2 |||
|ambient_swamp3 |||
|ambient_teeth |||
|ambient_teleport |||
|ambient_thrum  |||
|ambient_thunder ||Set `spawnflags` 4 for Regular more frequent thunder, set `spawnflags` 16 for randomized thunder.  Setting `wait` specifies interval time (default 20).  Setting `target` will run targets when thundering, useful to target switchable light(s) and/or lightning sprites for lightning effects.|
|ambient_waterfall |||
|ambient_water_fall |||
|ambient_whnoise |||
|ambient_zzxzz |||

# Specialty Ambient Noises

#### ambient_generalpurpose 
Useful to set a custom looping ambient noise
`noise` - Set to the sound file to play, for example `ambient/demonwind.wav`.  Do not include quotation marks.
