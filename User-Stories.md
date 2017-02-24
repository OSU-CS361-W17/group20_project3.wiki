# User Story 1 - Getting the coordinates for firing
**Card:** As a user, I want the AI and myself to be able to pick out coordinates to fire at, so that I can shoot at a specific square on the board.  

**Conversation:**  
* When the user chooses where to fire coordinates will be received from the form on the web page, so that the user can pick where they want to fire.
* The AI can't think about where to fire at, but will instead pick random coordinates.
* The coordinates should be between 1-10 in order to function, so this should be incorporated and tested.

**Confirmation:**  
This user story will be confirmed by the following method in MainTest.java: 
* testFireAt()

The user story is finished when the function will place values between 1 and 10 into the variables "row" and "col". If the function itself succeeds in communicating with the web page, then the variable assignment has succeeded. 

testFireAt() is shared between this user story and user story two. This is because both user stories cover different parts of the firing feature, but exist in the same function.

# User Story 2 - Using firing coordinates to record hit or miss
**Card:** As a user, I want to know when hits or misses occur, so that I can see the results of my firing and know when the game has been won. 

**Conversation:**
* A check will be made to determine if the coordinates chosen (by the AI or user) will hit or miss a ship on the board.
* Data will be stored in arrays for hits and misses so that they are monitored for the user.
* Results of hits and misses will be sent to and shown on the board via different coloratiins for the user to see.
* The user will know when they have won when all the opponent ships are red.

**Confirmation:**  
This user story will be confirmed by the following method in MainTest.java: 
* testFireAt()

testFireAt() is shared between this user story and user story two. This is because both user stories cover different parts of the firing feature, but exist in the same function.
