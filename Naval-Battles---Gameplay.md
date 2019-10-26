{Shiva}
# GAMEPLAY
Naval Battles is a classic 2-player turn-based battleship style game._**In the actual code it has four files and they work on different states: GameLogic, GameState, GameResources, GameController.**_ 
### Starting the match 
A player will not be able to change the position of the ship once the game starts but they will be able to choose the position when the match starts, that is, arranging the ships along the length of the grid or along the width. After this there will only be the option of fire. the player will only have to choose where to fire and the player who sinks all the enemy ships will win. 

### During the match 
When the player selects one of the two options: 
- player vs. player 
- player vs. AI 
then the game screen will appear with a sound implying that the game has started. The player who gets the first turn depends on RNG (Random Number Generator) and when the first player's turn is going on then the other player can not play his turn but he can have a visual showing what cells from the grid is the other player is selecting and when "Fire" button is pressed then the cells that have enemy ships should be covered by red cross(x) that signify a hit and other cells should be covered with zeros implying no hit(0). 
  
### Rules 
since this will be a turn based game the rules for both the players will be the same and they are mentioned below: 
1. A player will win when all the ships of enemy player are sunk, that is, when the hits are equal to the enemy ship's health points then  a ship is sunk. 
2. If one player is not a clear winner then the winner will depend on the totol score of the game, that is, if player one has higher score then he is the winner. 
3. The hits to a ship to sink it can take place in one turn or in the following turns. 
4. An illegal move would be if a player hits one cell that is already hit, again.  

## Mechanics 
  ### legal move 
A legal move will be when a player ship is hit or it is missed. 
  ### Illegal move 
When one cell that is already hit is hit again then this would be an illegal move. 
  ### Enemy ship sunk 
When ship's health points equal to enemy hits. 
  ### Score
the number of enemy ships sunk with the number of friendly ships remaining will form the total score. 
  ### Types of ships
To make the game more interesting different types of ships can be added to the game which means ships with different health points. <br/>
          
          1. Carrier = 5 
          2. Battleship = 4 
          3. Cruiser = 3 
          4. Submarine = 2 
          5. Patrol Boat = 1   

  ### Special abilities [Advanced] 
We can also provide special abilities to different classes of ships but that would make the game more complicated so we try to keep the game simple. 

### Ending the match 
 - if the scores of both the players are tied then the mach will come to a draw but if the score are different then there will always be one winner and the best scenario would be if all the enemy ships are sunk. 