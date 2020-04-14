## **Design Question:** "Would a shooting mechanism in a shooter game be considered intuitive and more realistic if the player has to fetch their own ammo from the enemy?"

### Survey questions: 
https://docs.google.com/forms/d/e/1FAIpQLSe3YzPURX2dNXlKK5XsbpFf8JO0iFp-DVAy4D65dLkjtgs-Ow/viewform?usp=sf_link


### Playtest results: 
https://drive.google.com/open?id=19yDWu3aRu5wBNlPG5fI2xnfHXB6r7IBT

### Playtest summary:
* Does the GUI help you in figuring out the gameplay? If not, why? --> Most players expressed confusion with the “Life remaining” indicator and the “Vulnerability” indicator. They thought the lives remaining were their own and not the turret’s and didn’t know the vulnerability indicator points out what color player should hit the turret with. The turret’s tip is also a bit misleading: for now, it represents the turret’s weakness, but a tester said it should have indicated the next bullet’s color instead.
* How did you find the ammo-grabbing mechanisms? --> The opinions are divided on this one. Some said it was easy, some said it was too hard, some said it was hard at first but turned out just fine…
* What do you think about the turret's shooting rate? --> Most testers said it was a bit too slow, or that it’s good for beginner level but should gradually pick up speed.
* Did you experience any other bug (that you haven't mentioned) while playing? --> Once in a while, the bullet would hit a corner of the turret then bounce off without taking life. 

--------------------------------------------------------------------------------------------------------------------
### Design questions, playtesting, team discussion and troubleshooting notes:

* How effective was the ammo-fetching mechanism in this dodge-ball setting? --> It felt like a fun concept during the brainstorming phase, but I and Alexandra had different expectations and perceptions of how the mechanisms should actually be working. Therefore, we had several disagreements during the execution of the gameplay. With all that said, taking the enemy’s weapon and throw it back at them is a fun concept that I would love to further refine.
* Was there any other bug? --> The complex shapes of the game’s assets make it a bit difficult to actually work on the collision detection. Collision detection is an important part while perfecting the gameplay, as the player will attempt to grab the ammo when it flies toward them: if they just slightly miss, the ammo would hit them and kill them instead. The majority of my process was spent on experimenting which range would be for the bullets to be “grabbable” so that the gameplay still feels intuitive.
* Are there any potential variations to the game? --> The game itself is a variation, but it would be interesting to see the turret changes its speed, or more colors being added. Ideally, it should keep the player on edge and occupied while trying to grab the right bullet; otherwise, the player would just hold the right color and run around aimlessly until the vulnerability switches.