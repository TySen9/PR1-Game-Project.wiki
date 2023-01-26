# High Steaks Requirements
* Tyrese Senior
* Daniel Mahoney
* Alexa Kralewska
## Description
A farmer receives a high volume of orders for the meat he sells over Christmas. Help him with preparing the delicacy he's known for - foie gras! Force feed the animals with steaks till they drop -  and take a breather to enjoy the golden apple the local beauty throws you... Merry Christmas!

## User Requirements
1. In this game you can move the farmer from side to side at the bottom of the screen.

2. The player will have health points that will be a visible indicator.

3. The player will be able to shoot projectiles at incoming animals in order to defeat them.

4. There will be 3 different enemies and a golden apple that heals the player if touched, these NPC's are different sizes.

5. When the player loses all of their health a game over screen shows up and you must restart.

6. When an animal is defeated u gain 5 score and when one gets through you lose 10 as well as 1 health, the goal of the game is to get to 70.

## Proposed Development
* IDE: Visual Studio 
* Programming Language: C#
* Game Engine: Unity

## Improvements
* An improvement would be to add a timer that stops once you reach the goal of 70 score.

* Another improvement would be add extra models for the projectiles such as carrots.

* Adding difficulty levels like increasing the spawn rate of animals or increasing their speed.

* A leaderboard for keeping the completion times of players in order provide a sense of competitiveness.

* levels that introduce new animals and movement patterns as well as powerups.

## Design 

* Our character has 5 health (shown at the top left corner) which decreases by 1 each time an animal passes you.

* Score is located in the bottom left of the screen and increases by 5 once you hit an animal and decreases by 10 when they get pass.

*A golden apple periodically enters the stage and if picked up restores the players health by 1, you cannot go over 5 health.

* General gameplay: hit animals with steaks to increase your score, winning the game at 70 points and collecting apples to make sure your health doesn't reach zero in case any animals make it pass.

## Testing

*losing Health
before hit
![image](https://user-images.githubusercontent.com/115786371/214969333-e66adf39-6dc1-4d9f-8c30-b6bdbb65c877.png)
after hit
![image](https://github.com/TySen9/PR1-Game-Project/blob/main/Screenshots/lose%20life%202.png)

*Scoring
before score
![image](https://github.com/TySen9/PR1-Game-Project/blob/main/Screenshots/before%20hit.png)
after score
![image](https://github.com/TySen9/PR1-Game-Project/blob/main/Screenshots/after%20hit.png)

*Gaining Health
Before apple
![image](https://github.com/TySen9/PR1-Game-Project/blob/main/Screenshots/before%20apple.png)
After apple
![image](https://github.com/TySen9/PR1-Game-Project/blob/main/Screenshots/after%20apple.png)

Win screen
![image](https://github.com/TySen9/PR1-Game-Project/blob/main/Screenshots/Screenshots/win.png)
Lose screen
![image](https://github.com/TySen9/PR1-Game-Project/blob/main/Screenshots/Screenshots/lose.png)

## Contributions

*Alexa: Research, added comments and wrote code Game over and difficulty and stopping score change once the game is lost.

*Tyrese: Primary code writing and troubleshooting and combining the research done into the final product.

*Dan: Research, made the wiki and word document for submission.

## Constraints & Evaluation

* Planned to use RPG Maker MZ to create our game, but due to assignment constraints, while the program is a viable, industry engine it wasn’t suitable to use in this scenario, so we switched to unity. 

* Due to Christmas holidays, the intended deadline for assessment gave us less than three weeks to work on the game properly, while also managing the other assignments due in at same time.  

* We had to plan a schedule to enable us to work together.

* We struggled to achieve the specific collision detection but using an “if” statement we defined the collision object. 

* Ran into a syntax error while writing the “target Rigidbody” code – fixed by reviewing contents and adding a semicolon and removing an unnecessary bracket. 

* While coding the health system, we forgot to add an “int” which stopped the game from running as intended until we reviewed another piece of code and fixed the mistake. 