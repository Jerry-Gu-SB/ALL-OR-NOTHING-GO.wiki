Writeup of some custom states and what the maps in the negative states do since ive never properly explained them at length (sorry)

## “Standard” Maps  
`MAP(counterHit) [Bool]`  
A map that checks the enemy’s counterhit_vulnerability map to see if they are in a counter-hittable state at the moment or not. If the enemy is attacking, then the counterHit map will change from 0 to 1, returning to 0 once their attack state ends.

`MAP(CHStarter) [Bool]`  
A map with a value of either zero or one that determines whether the current combo being performed by p1 had a counter-hit starter or not. This is typically referenced for scaling purposes.

`MAP(starterLevel) [Int]`  
A map with a value ranging from 1 to 4 that is referenced by the comboTimer map to determine what tier of untechable decat to begin at.

`MAP(comboTimer) [Int]`  
A map that ticks up for every frame where the opponent is in hit-stun. It does exactly what the name implies, it simply tracks the time of a combo in frames, and is referenced by other maps.

`MAP(untechMOD) [Int]`  
A map that is multiplied against hitstun values to cause the to decrease as a combo goes for longer

`MAP(CR) (combo rate)`  
The “CR” map, or “Combo Rate” Map is one that applies damage scaling to all the attacks done in a combo after the first hit. It is a flat rate applied universally across the cast and is multiplied with all the other scaling values to produce the final dmg value

`MAP(sparkDistX)`  
Used for calculating p2’s distance in order to place a hitspark. -p2dist x * 0.25 is the formula

## Custom States
`StateNo 5220 - [Wall Bounce]`  
Wall bounce hurt state. The enemy will fly as far as possible and will either ground recover or slam into (and subsequently bounce off of) a wall.

`MAP(wallBounce_yVel) [Int]`  
map(wallbounce_yvel) is a map that can be used in the Attacker’s Attack State to set the Y velocity of the enemy character when they bounce off the wall.

`MAP(wallBounce_boomerang) [Bool]`  
wallbounce_boomerang is a map that, like wallbounce_yvel, can be used in the attacker’s attack state, and is then accessed by the enemy in their hurtstate (Stateno 5223). Unlike wallbounce_yvel, boomerang instead causes the wall bounce to send p2 off the wall a distance proportional to p1’s distance at the moment they hit the wall.

`StateNo 5225 - [Wall Splat]`  
Sends the opponent into the wall but instead of bouncing off they just stick to it, sliding to the ground before ending up in a knocked-down state.

`StateNo 5235 - [Corner Only Wall Bounce]`  
Identical to wall bounce state, but happens only in the corner instead of just hitting the edge of the camera.

`StateNo 5255 - [Ground Bounce]`  
bounce dat nigga off the floor 
