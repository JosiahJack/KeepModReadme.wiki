There are numerous weapons available.  Below is a chart listing each weapon with its stats.  The impulse value given below is the internal number used by the code to switch to that weapon; this can be used via the console by entering `impulse ###` console command and replacing \### with the desired number from below to switch directly to that weapon without the need for pressing a slot's keyboard key multiple times.  Also possible to add new keybinds for specific weapons by adding `"bind" "keyhere" "impulse ###"` in your config.cfg file and changing "keyhere" to desired keyboard key.

Further down is a chart listing the keyboard key defaults for each weapon 'slot' and the weapons in that slot.

Some weapons are _override_ weapons.  An override will fully replace a weapon, for instance the Shadow Axe replaces the standard Axe.  Overrides are not given by CheatCommand, refer to [Cheat Codes](https://github.com/JosiahJack/KeepModReadme/wiki/Cheat-Codes) for more info.

## Weapon Info

|Name|Entity|Source Mod|Damage|Description|Ammo|Impulse|
|----|------|----------|------|-----------|----|-------|
|Axe|weapon_axe|Keep|20|Weakest weapon.  Simple axe with a few different swing angles.  Possible to change from ID1 axe model to AD axe by setting `useold_axe` to 1 in a level's worldspawn.|None|1|
|Crossbow|weapon_crossbow|ITS|100, 110|Fires either normal bolts or poison bolts.  Poison bolts cause poison debuff and do more damage.  Excellent stealth weapon since enemies can be shot without angering them.|Bolts, Poison|178|
|Grenade Launcher|weapon_grenadelauncher|ID1|100-120(120)|Lobs an explosive that explodes in 2.5 seconds|Rockets|6|
|Laser Cannon|weapon_laser_gun|Hipnotic|18|Fires lasers in an alternating pattern of 2 blasts at once then 1 blast.  Lasers ricochet off walls up to 3 times but lose 10% damage with each ricochet with a 15% chance of not ricocheting.  Very rapid fire.|Cells|9|
|Lava Nailgun|weapon_lava_nailgun|Rogue, Keep|15|Lava variant of the Nailgun.  Fires red hot nails that pierce armor.  Cannot hurt Hephaestus (monster_lava_man).  Only does 9 damage against players.  Added weapon pickup for Keep mod; in rogue you would be given this once lava nails were picked up and nailgun was obtained.|Lava Nails|60|
|Lava Super Nailgun|weapon_lava_super_nailgun|Rogue, Keep|30|Lava variant of the Perforator.  Fires red hot nails that pierce armor.  Cannot hurt Hephaestus (monster_lava_man).  Only does 18 damage against players.  Added weapon pickup for Keep mod; in rogue you would be given this once lava nails were picked up and perforator was obtained.|Lava Nails|61|
|Thunderbolt|weapon_lightning|ID1|30 per 0.1 seconds|Fires a continuous stream of lightning.  Discharging in the water causes damage in a 35 * cells radius with 35 * cells damage, then drains cells to 0|Cells|8|
|Mjolnir's Hammer|weapon_mjolnir|Hipnotic|50, 70 to zombies, Lightning is 80 initially, then 30 every 0.2s|More powerful melee weapon that does powerful blunt force but also shoots out lightning at any nearby enemies when hit on the ground.  Lightning continues to hurt its target until the target reaches 0 health or moves out of range.  Firing in water has the same discharge effect as the lightning gun damaging everything in a 35 * cells radius with 35 * cells damage, then drains cells to 0.|None/Cells if ground hit|177|
||weapon_||||||
||weapon_||||||
||weapon_||||||
||weapon_||||||
||weapon_||||||
||weapon_||||||
||weapon_||||||
||weapon_||||||

## Weapon Slots
|Keyboard Key|Slot's Weapon 1|Slot's Weapon 2|Slot's Weapon 3|Slot's Weapon 4|
|---|---|---|---|---|
|-|Example-> Override 1->Override 2|Example|Example|Unused|
|1|Axe-> Shadow Axe-> Chainsaw|Grapple|Mace||
|2|Shotgun-> Blaster|Elemental Tome(Ice)|||
|3|||||
|4|||||
|5|||||
|6|||||
|7|||||
|8|||||
|9|||||
|0|||||