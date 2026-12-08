## Name: Jon Tyler Munar
### Module: 011


### Date: 12/07/2026

#### Goals for this Module
- [ ] Finish Digital Prototype

#### Progress
- **What I accomplished**:
  - Finished ALL necessary screens for game (Title screen, player select screen, main game, win screen displaying which player won)
  - Implemented a fully functional dice that displays roll value in a dice panel, and functional items that alter the roll value when clicked
  - Created coin panel to display coin counts of each player
  - Created a "player" slider on the player select screen
    - This slider determines how many players will be participating, and depending on the value, activates the necessary coin counts in the panel
      and player sprites to be displayed

- **Challenges faced**:
  - Originally intended to make the items simple 2D images to take effect if the mouse made contact with it
    - This posed as a problem as they were attached to the dice panel, which was a UI element and therefore took
      collision priority over the UI image items
 
- **Solutions**:
  - Instead, I made the items buttons that altered the roll value as necessary and set their visibility to false when clicked

#### Learnings
- N/A

#### Free Thinking
- May potentially add an option to alter the quota for dollars, not only for different experiences between players but also
  a default of 60 appears to be excessive

#### Next Steps
- Implement turns, waypoint system for players, and tile effects if a player lands on one.
