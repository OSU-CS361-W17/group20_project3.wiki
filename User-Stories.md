# User Story 1 - Adding military ships with stealth
**Card:** As a user, I want the Submarine and Battleship military ships to not be detected by scan, so that the game has an added element and can't be played solely through scanning.

**Conversation:**  
* This adds another element to the game - some ships won't be findable with the scan feature. 
* If a scan finds one of these ships, it should simply return a message as if it hadn't actually found anything. 
* Scans that really don't find ships and scans that find normal ships should be left unchanged. 
* We'll have to make it clear that the ships do exist, but can't be found. Otherwise the user might think they've won by hitting all the non-stealthed ships, but not realize there's more. 

**Confirmation:**  
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO 

# User Story 2 - Civilian ships sinking in one hit
**Card:** As a user, I want civilian ships that sink in one hit, so that the game is more interesting and fun.

**Conversation:**
* These ships will be of length=3 and length=1. 
* The length=1 ship will sink in one hit regardless, but the length=3 ship will take some more work. The best route seems to be to make the other parts of the ship appear as "hit" and update the model accordingly. 
* This will be part of the model changes - the ship will now be either a civilian_ship or a military_ship (subclasses with inheritance)

**Confirmation:**  
TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO TODO 
