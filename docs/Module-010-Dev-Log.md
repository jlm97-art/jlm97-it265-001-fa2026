## Name: Jon Tyler Munar
### Module: 010


### Date: [11/30/2026]

#### Goals for this Module

- [ ] Finish digital prototype of board game on Unity
- [X] Convert project to a 2D space

#### Progress
- **What I accomplished**:
  - Converted the whole project into a top-down 2D view, recreated the board
  - Created the players, title screen, player select screen
  - Finished the scripts for switching screens, scrolling backgrounds, and player slider for amount of players
- **Challenges faced**:
  - Scaling the board in a way where the player is able to get a full view of the board
- **Solutions**: 
  - Attached the main camera to the player, in which this camera will be passed to each player whenever it is their turn
  - Added a "zoom out" button to give the players a full view of the map

#### Learnings
- Sprites are images mainly used in a 2D space
  - Sprites can be static, in which they can be applied onto images or shapes (such as in Unity), or they
    can be animated
- Sprites are distinct from 3D models as they project image data.
- Sprite objects, or game objects in general can have colliders, which check for any collision with another object.
- These colliders can be "triggered", in which for example two colliders may make contact with each other for different effects.
#### Free Thinking
- Altered the map design slightly from the physical prototype for better symmetry
- Removed and changed some board tiles for better balance of coin-collecting

#### Next Steps
- Create waypoint system for player movement across the board, and system for movement based on dice rolls
- Create script for turn order, and for deciding which players are present based on player slider value
