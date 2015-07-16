**P1 -- update GDD to reflect current idea**

**And start filling in milestones**

## Game Design
### Objective
Jump up vertically through each level facing different obstacles to reach the end of each level.    

### Gameplay Mechanics
The game uses normal platformer physics. A player can move and jump. They will have to jump up and hop around different platforms- some platforms will have enemies that they will have to kill to continue to stand on the platform to make their next move. In order for them to move left and right they will have to tilt the screen in the direction that they want to go.

//May give power ups the further they make it through each level giving certain powers

### Level Design

Will most likely make around 20 different levels with the levels increasing in difficulty as the player completes each level. 

Since the player has to jump up it will have a vertical layout.

The levels will have increasingly more enemies and trick platforms as they move through. 

//Considering making each level timed so that the player is forced to finish it within a certain time frame.

## Technical
###Scenes
* Main Menu (needs continue button to avoid level select when possible)
* Level Select
* Gameplay

### Controls/Input
  * Tap to jump
  * Tilt to move left and right

### Classes/CCBs
* Scenes
  * Main Menu
  * Level Select
  * Gameplay

* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Enemy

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
* Implement platformer physics
  * Add gravity to all entities/objects
  * Entity movement
    * Jump
    * Climbing
    * Resolve player/enemy death
* Control scheme for player
*Get tilt working
*Put app on phone

### Week 5 (7/21 - 7/25/2014)
*Make main menu
*Work on camera to follow character through level
* Implement enemy physics 
* Resolve player/enemy death
  *Handle game over
*Start level design

### Week 6 (7/28 - 8/1/2014) - _finishing core gameplay_
* Continue to work on level design
  *Refine/polish levels
*Start user testing

### Week 7 (8/4 - 8/8/2014)
* Level select scene
* Determine what other polish is needed

### Week 8 (8/11 - 8/15/2014) - _finishing the polish_
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible



