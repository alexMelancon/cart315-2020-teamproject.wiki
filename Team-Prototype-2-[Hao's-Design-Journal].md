## **Design Question:** "Can a racing game be successfully integrated into a 3D orbital variant and positively engage players?"

### Questions for surveys:

* What do you think about the color-changing lane system that affects player's speed --> It's a cool mechanism to have, although the UI could be modified to better remind the player what color they currently are (instead of simply changing the flag color and the car color), like a square in a corner whose color changes depending on the player's color. 

* How do you find the size of the planet (or the player) in relation to the control change? --> The player's size is correct, but perhaps the planet size is too small in comparison to the camera, thus when the camera reverses itself it makes the navigation very confusing.

* Is the winning objective clear to you or would you like to win against the “turtle” with speed, or rather: who got the most points in a determined amount of time? --> It's more the question of having the options to choose in-game rather than have the winning condition one way or another. The current winning condition is fine, but it would actually be beneficial for the player to know where they are comparing to the AI enemy (the turtle) so that the presence of the enemy is clearer and more effective. Perhaps we can show the turtle's score alongside the player's score?

--------------------------------------------------------------------------------------------------------------------
### Design questions, playtesting, team discussion and troubleshooting notes:

* **How to make the color-based system relevant in another gameplay and in this case, relevant on an orbitary platform** --> There is still the core idea of changing the feel of the stage through switching through one color to another. Basically, without the racing mechanism, the game is an open world, as in the player can move everywhere on every lane. They can also keep to one single lane if they want. However, if the player wants to win the race game, they have hit the maximum speed (which is the only speed that allows them to move faster than the turtle), and only by jumping on the right color lane they will be allowed to do that. However, the checkpoints' randomized color system makes it tricky to hit the right color lane sometimes: the player has to keep moving on in slow-speed before they see the correct color lane. The orbitary platform aids the gameplay in the sense that the player can keep on racing forever on circular lanes, and the randomized checkpoint colors make the experience wildly expanded (no race is the same). 

* **Was there any other bug?** --> The camera vertigo was initially a bug, but we decided to keep it as it adds to the extra challenge and scene-changing experience. However, despite us having getting used to it, many testers were thrown off by the sudden change and suggested that maybe the camera rotation should be slower (or the planet should get bigger to compensate for the change). The turtle animation is also not refined (as it is rotation wildly). The roads being higher than the planet also makes the interface a little strange (as the player seems to be submerged by them); however, adding another mesh collider makes the collision detection buggy again.

* **Are there any potential variations to the game?** --> As it's been said, the player can have the option to choose between different winning conditions. The player can also be encouraged to go to the "good" lane if they can get extra points upon going through the checkpoint with the same color of the road.
