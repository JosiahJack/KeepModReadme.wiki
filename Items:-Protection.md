These items provide protection to the player of various sorts, whether by replenishing health and armor, or providing some other protective ability against attacks or the environment.

### item_armor1
armorvalue: 100

armortype: 0.3

Green/Blue armor that provides 100 armor points (armorvalue) and protects against 30% damage (armortype).  The damage that would have been subtracted from health is what is subtracted from the player's armor points.  E.g., protects against 10 damage, lose 10 armor points instead of 10 health.  Formula: save = ceil(armortype * damage) in other words, 'health saved' = 'rounded up'(0.3 * damage).