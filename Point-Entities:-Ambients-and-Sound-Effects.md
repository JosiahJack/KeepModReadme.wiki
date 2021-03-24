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
|ambient_bublfals|ambience/bublfals.wav||
|ambient_comp_hum|ambience/comp1.wav||
|ambient_drain|ambience/drain.wav||
|ambient_drip|ambience/drip1.wav||
|ambient_drone|ambience/drone6.wav||
|ambient_eerie|ambience/rych1.wav||
|ambient_factory|ambience/factory.wav||
|ambient_fan_blowing|ambience/fanblow.wav||
|ambient_flies|||
|ambient_flouro_buzz|ambience/buzz1.wav|Fluorescent Light Buzzing Noise, yes fl**o**uro is a typo [sic]|
|ambient_flys|||
|ambient_grinder|||
|ambient_hevifals|ambience/hevifals.wav||
|ambient_highwind |||
|ambient_hum1 |||
|ambient_humming ||`spawnflags` 4 changes to Nehahra's sound effect that it used on its `ambient_humming` entities.  Provided for completeness.|
|ambient_lapping |||
|ambient_lapping2 |||
|ambient_lavagurg |ambience/lavagurg.wav|Lava Gurgling Noise, deeper pitched than water gurgling, sounds viscous|
|ambient_light_buzz |ambience/fl_hum1.wav||
|ambient_machines |||
|ambient_nehum |||
|ambient_rain ||Change `count` to 0 for Rain Runoff (default), 1 for Steady Rain, or 2 for Heavy Rain|
|ambient_riftpower |||
|ambient_running_lava |||
|ambient_running_water |||
|ambient_rushing |||
|ambient_sizzle |||
|ambient_stargate_hum |||
|ambient_suck_wind |ambience/suck1.wav||
|ambient_swamp1 |ambience/swamp1.wav||
|ambient_swamp2 |ambience/swamp2.wav||
|ambient_swamp3 |||
|ambient_teeth |||
|ambient_teleport |||
|ambient_thrum  |||
|ambient_thunder |ambience/thunder1.wav|Set `spawnflags` 4 for Regular more frequent thunder, set `spawnflags` 16 for randomized thunder.  Setting `wait` specifies interval time (default 20).  Setting `target` will run targets when thundering, useful to target switchable light(s) and/or lightning sprites for lightning effects.|
|ambient_waterfall |||
|ambient_water_fall |||
|ambient_whnoise |||
|ambient_zzxzz |||

# Specialty Ambient Noises

#### ambient_generalpurpose 
Useful to set a custom looping ambient noise
`noise` - Set to the sound file to play, for example `ambient/demonwind.wav`.  Do not include quotation marks.

#### ambient_custom_sound 
Plays one of 3 different sounds at randomized interval.
`noise` - Set to the 1st sound file to play, for example `ambient/demonwind.wav`.  Do not include quotation marks.
`noise1` - Set to the 2nd sound file to play, for example `ambient/demonwind.wav`.  Do not include quotation marks.
`noise2` - Set to the 3rd sound file to play, for example `ambient/demonwind.wav`.  Do not include quotation marks.
`impulse` - The sound channel to use, 0 - 7, 0 is default.
`impulse` - The sound channel to use, 0 - 7, 0 is default.

#### ambient_custom_wind
Randomly plays wind gust sounds at randomized intervals.
Sounds to play:
> * ad171/ambience/windgust1.wav
> * ad171/ambience/windgust2.wav
> * ad171/ambience/windgust3.wav
> * ad171/ambience/windgust4.wav
> * ad171/ambience/windgust5.wav
> * ad171/ambience/windgust6.wav

#### ambient_custom_wood
Randomly plays wood creaking sounds at randomized intervals.
Sounds to play:
> * ad171/ambience/woodcreak2a.wav
> * ad171/ambience/woodcreak2b.wav
> * ad171/ambience/woodcreak2c.wav
> * ad171/ambience/woodcreak2d.wav

#### ambient_custom_chime
Randomly plays chime sounds at randomized intervals.
Sounds to play:
> * ad171/ambience/chimes.wav