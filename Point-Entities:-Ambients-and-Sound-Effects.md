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
|ambient_flies|ambience/bugs.wav||
|ambient_flouro_buzz|ambience/buzz1.wav|Fluorescent Light Buzzing Noise, yes fl**o**uro is a typo [sic]|
|ambient_flys|misc/flys.wav||
|ambient_grinder|ambience/grinder.wav||
|ambient_hevifals|ambience/hevifals.wav||
|ambient_highwind|ambience/highwind.wav||
|ambient_hum1|ambience/hum1.wav||
|ambient_humming|ambience/humming.wav|`spawnflags` 4 changes to Nehahra's sound effect (ambience/maydn.wav) that it used on its `ambient_humming` entities.  Provided for completeness.|
|ambient_lapping|ambience/wat_amb.wav|Gentle water noise, useful for edges of pools or by dock posts.|
|ambient_lapping2|ambience/wat_cave.wav|Similar to lapping but more echoey as if in a cave.|
|ambient_lavagurg|ambience/lavagurg.wav|Lava Gurgling Noise, deeper pitched than water gurgling, sounds viscous|
|ambient_light_buzz|ambience/fl_hum1.wav||
|ambient_machines |ambience/begths.wav||
|ambient_nehum |ambience/filt.wav||
|ambient_rain |ambience/rain.wav|Change `count` to 0 for Rain Runoff (default), 1 for Steady Rain (ambience/rain3.wav), or 2 for Heavy Rain (ambience/rain2.wav).  Uses ambience/rain3.wav if count is higher than 2 or lower than 0.|
|ambient_riftpower |ambience/riftpowr.wav||
|ambient_running_lava |ambience/runlava.wav|Lava river noise|
|ambient_running_water |ambience/runwater.wav|Water river noise|
|ambient_rushing |ambience/rushing.wav||
|ambient_sizzle |ambience/amsizl.wav||
|ambient_stargate_hum|ambience/sgatehum.wav||
|ambient_suck_wind|ambience/suck1.wav||
|ambient_swamp1|ambience/swamp1.wav||
|ambient_swamp2|ambience/swamp2.wav||
|ambient_swamp3|ambience/swamp3.wav||
|ambient_teeth|ambience/teeth.wav||
|ambient_teleport|ambience/hum1.wav|The breathy noise used by `trigger_teleport`|
|ambient_thrum|ambience/thrum.wav||
|ambient_waterfall|ambience/waterfal.wav||
|ambient_water_fall|ambience/wat_fall.wav||
|ambient_whnoise|ambience/whn.wav||
|ambient_zzxzz|ambience/flash.wav||

# Specialty Ambient Noises

#### ambient_generalpurpose 
Useful to set a custom looping ambient noise
`noise` - Set to the sound file to play, for example `ambient/demonwind.wav`.  Do not include quotation marks.

#### ambient_thunder
Plays ambience/thunder1.wav.
`spawnflags` - 4 for Regular more frequent thunder
`spawnflags` - 16 for randomized thunder.
`wait` - specifies interval time (default 20).
`target` - will run targets when thundering, useful to target switchable light(s) and/or lightning sprites for lightning effects.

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