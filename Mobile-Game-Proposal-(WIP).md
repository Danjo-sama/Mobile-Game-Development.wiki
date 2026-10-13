## Game Information:
I currently intend to make an endless-runner-style 2D platforming game with simple one-button controls. Played in landscape mode, the player taps the screen to swap gravity between forcing towards the bottom or top of the screen, and move between procedurally generated platforms and obstacles. It would be an arcade-style high-score setting game, gradually increasing the speed of gameplay to increase the difficulty of the game. It will keep an all-ages audience due to its simple gameplay and light theming to broaden the audience as much as possible.

At current, a bonus feature I would like to use a leaderboard system to let players track their high scores in comparison to other players in the "Endless" mode. I plan to do this through the Unity Leaderboard system. To increase playability, I would like to include a level system to encourage the player to learn how to overcome certain obstacles before they are used in the endless mode.

Below is a sketch of the general gameplay made in Figma:

<img width="710" height="350" alt="image" src="https://github.com/user-attachments/assets/0f4cb0a2-8499-4928-aa0e-162045560022" />

The player taps the screen to make the character switch gravity and fly towards the top of the screen. I am thinking about whether this may be better suited to a swipe gesture if I want to put more controls into the game. The arrows in the sketch show the player moving to the top of the screen to avoid the alien obstacle as well as the pit in the ground - 2 example obstacles which will require the gravity switch to avoid. I will also include floating platforms near the middle of the screen to force the player to make decisions of when to switch gravity.
An important thing to note about the gravity switch is it should only be possible while the player is touching the ground to prevent "flying".
The score is attributed to the distance the player travels. This score is anchored to the top-left of the screen so that it stays out of the way of the main gameplay. The pause button will be anchored to the top-left of the screen for similar reasons.
The gameplay will likely fill the whole screen to accomodate all screen sizes. However it will be played in landscape mode to allow the player to see enough obstacles ahead of them and be able to react to them.