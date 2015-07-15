**P1 -- update GDD to reflect current idea**

**And start filling in milestones**

## Game Design
### Objective
Jump up through each obstacle without letting the bottom of the screen (possibly acid or some type of water?) catch up to the player.   

### Gameplay Mechanics
The game uses normal platformer physics. A player can move and jump. They will have to jump up through gate like obstacles as well as hop around different platforms- some platforms will have enemies that they will have to kill to continue to stand on the platform to make their next move.

//May give power ups the further they make it through each level giving certain powers

### Level Design

Still considering making different levels or making an endless scroller. 

If endless scroller, the player will have to use the same mechanics throughout the game, will try to make it harder as they get further in the game.

If different levels, the levels will become increasingly more challenging. 

Since the player has to jump up it will have a vertical layout.

//Levels should be focused around a single puzzle that either introduces a new mechanic, tests the players recall of an old mechanic, or combines mechanics to create a more challenging experience.


## Technical
###Scenes
* Main Menu (needs continue button to avoid level select when possible)
//* Level Select
* Gameplay

### Controls/Input
  * Swipe based controls
  * Swipe left/right to move left/right
  * Swipe up to jump
  * Tap to cancel movement
  * When near ladder, swipe up/down to climb
  * Tap and hold to rewind time

### Classes/CCBs
* Scenes
  * Main Menu
  * Level Select
  * Gameplay
* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Enemy
  * WorldObject (abstract superclass)
    * Keys
    * Gates


## MVP Milestones
### Week 3 (7/7 - 7/11/2014)
* Implement platformer physics
  * Add gravity to all entities/objects
  * Entity movement
    * Jump
    * Climbing
    * Resolve player/enemy death
* Control scheme for player

### Week 4 (7/14 - 7/18/2014) - _finishing a playable build_
* Implement keys and gates
* Rewind implementation -- get started on this ASAP!!
  * Start implementing objects immune to rewind

### Week 5 (7/21 - 7/25/2014)
* Finish and polish rewind implementation
* Level design -- playtest often!!
* Save user data -- how many bacon collected in each level

### Week 6 (7/28 - 8/1/2014) - _finishing core gameplay_
* Refine levels -- playtest even more often!!
* Refine control scheme

### Week 7 (8/4 - 8/8/2014)
* Level select scene
* Determine what other polish is needed

### Week 8 (8/11 - 8/15/2014) - _finishing the polish_
* Work on rewinding particle effects
* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible



