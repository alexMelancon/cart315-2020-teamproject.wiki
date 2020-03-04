## **Design Question:** "Can a 3D orbital version of the snake game be a viable modern take on this old classic?"

### Questions for surveys:

* What do you think about the snake’s navigation (that consists of only 2 buttons)? --> It's intuitive and fun and actually easier to control than the traditional 4-buttons gameplay. 

* Is the shooting mechanism distracting? --> The shooting mechanism in itself is not distracting but a fun addition, since the player navigation is reduced to 2 buttons instead of 4. It's a fun way to give additional challenges to the simple gameplay as the player has to pay attention to both the "enemy" on the sky and the obstacles on the ground. However, some of the players don't actually use the shooting mechanism but resorted to just dodging the "enemy" instead. One also said that maybe a keyboard trigger would actually be more intuitive than the current mouse button trigger.

* How do you find this prototype's 3D display comparing to the usual 2D platform? --> It's a very visually pleasing display, although the current platform design makes the game feel slightly easier than the traditional game (it's very easy to dodge obstacles.

--------------------------------------------------------------------------------------------------------------------
### Design questions, playtesting, team discussion and troubleshooting notes:

* **How to implement a snake's movement on a planetary platform? ** --> I was responsible for implementing the snake's movements on the platform. Putting an object (with multiple parts) on a platform that is also influenced by a gravity control turned out to be much harder than we thought. First, the scripts that determine the snake's potential actions-reactions are assigned to a global player object, but all the tail parts need to follow the head object. This situation creates a number of problems:
   - When adding a new body part to the snake, the instantiated object didn't know where to appear. This problem was most prominent at the beginning of the game before the snake started moving and its direction was registered: All the added body parts are clustered in the same position (the head's position). There is not really a way to fix this problem, and so we created a predetermined number of tail parts first.
   - And what about when the snake is already moving? We can't instantiate a new body part in the same position as the snake's last body part either since it would look as if no new part was created. We also had trouble finding a "new" position for it to appear in, as it requires not only the distance between body parts but also the direction where the last body parts were going (different from the head's direction!!). So a simple solution would be to create an ever-growing array that appends the last tail part's position every frame to itself; therefore, whenever a new body part is created, it goes to retrieve the last body part's position 3 frames earlier (and we can change the number of frames here to change the distance between body parts).
   - But then the tail parts don't stay put in one trail when the player changes rotation (with A & D) --> It is because the tail parts were at first children of the Player object, thus they inherited its' every position and rotation changes. What we did was to assign the player object to another GlobalPlayer object with no rotation/translation, then make the Player object and the tail parts its child. This way, the tail parts become the Player object's siblings and would not be affected. I also created an ever-growing list that stores the snakehead's position every frame; then I have all the tail parts trace the head's position every 3 frames back, then 6 frames, and so on. Therefore, as long as the snakehead's movement is smooth, the tail will inherit a very aesthetically pleasing visual effect.

* **Was there any other bug? ** --> The shooting mechanism made the snake flips itself and occasionally commit suicide. We found out it was because we accidentally assigned the Shoot script on 2 GameObjects, thus creating two bullets (with RigidBody) simultaneously in the same position; one of these 2 bullets ended up hitting the snake instead (talking about self-sabotaging!). Also, the obstacles' collision detection is not completely accurate.

* **Are there any potential variations to the game? ** --> The timer right now is a bit redundant, but we can create an alternative "Survival" mode that consists of more challenging obstacles, a predetermined length (say, 50 body parts?) and a timer: the player, in this case, will need to survive the playground as long as they can. A randomly-generated set of obstacles can also be an interesting addition to the game.


--------------------------------------------------------------------------------------------------------------------
### Resources and references:
* Inspiration: Planet Snake Game by RaptorCat: https://www.youtube.com/watch?v=5hpH1Rhq5gQ
