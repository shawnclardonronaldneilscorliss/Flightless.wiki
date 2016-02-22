# # Welcome to the Flightless wiki!
By: Shawn Corliss
Date:Feb 22/2016

1. General overview
This is the design document for Flightless, which is an original video game featuring an Owl named Bjorn. Flightless is a 2D game that uses side scrolling mechanics, tile and sprite based graphics in an isolated world Bjorn is on a journey to find his way home while battling his insatiable hunger. 
2. Target system
The target system for Flightless today is a computer running visual studio 2010 accompanied with Allegro version 4.4.2. Flightless will run on both x64 and x32 environments. This game contains no platform dependencies and Flightless should be should be a quick port to other operating systems and hardware. 
3. Flightless Story
Flightless is the survival story about a flightless owl that falls from his perch in his barn. Journey with this owl as we attempt to survive and find safety in a wonderful and sometimes hostile world.The player takes on the role of Bjorn, a hungry and lost owl who must venture onwards while searching for his home. 
4. Theme
The proposed tone of this game is light hearted and the gameplay engaging. The tone will be set not only by the graphic presentation but also by the ingame music and sound effects. Using a light hearted score, Hidden Keys: Melo[1] courtesy of Dirk Mallwitz, coupled with light and often humorous sound effect should shape the tone of fun and light that I am looking to achieve.
5. Mechanics
Below is design of the mechanics of the game. The video, input and game options are showcased. 
5.1 video
As stated in the general overview the Flightless is a sprite and tile based side scroller. 

Figure 1

Seen in figure 1 the player, along with all of the sprites are rendered and drawn into the video buffer which moves on the x axis to the left. The horizontal movement is based on the frames per second(FPS), which is set to 60 FPS, where each turn through the main game loop will increment the video buffer on the maps x axis by 1 pixel. 
5.2 User Interface
 
Figure 2
As an overview figure 2 provides the partitioning of the screen. In blue, located in the top right corner, is the player health indicator. The player area is in red and the world setting or background is shown as black. From a design perspective this scale of play area to background area helps give a feeling of smallness to the protagonist.
5.3 Player movement
Bjorn’s movement is controlled by the up, down, left and right arrow keys. As seen in figure 3 Bjorn can move in four axises and we can see that moving to the left requires an increased movement speed.

Figure 3
More than just a design choice, the player must have a +1 to the left movement speed as it has to compete with the scrolling movement of the world, which is one to the right. Another way to state this is that the player movement speed to the right is 3+ world scrolling speed which is 4 and both the left and right speeds must be equal.  Bjorn can also attack, which is to peck the ground, with the space bar. This can be held to rapidly attack but doing so will hinder his movement speed. The last movement that Bjorn can use is digging. Bjorn can dig by pressing the “D” key. When bjorn digs in, the world stops scrolling and Bjorn cannot be injured by the snake...but Bjorn does not get off scot-free as his health will still chip away whilst buried. 
5.4 Gameplay
The gameplay of Flightless is that of survival. The player immediately starts off in a scrolling landscape pushing the player forward to the end of the level. Bjorn, the owl, is free to move around the player area, as defined in 5.2 user interface, and must eat to endure the journey. Bjorn is slowly running out of heath as he is whisked away ever moving forward. At this stage in the game there are only bugs to eat which only minisculely and temporarily replenish his health. Bjorn’s consumption of the worms is a two stage process which is to injure then eat, and if Bjorn fails to eat an injured bug then it will flee not giving its health to him. The snake will spawn every 400 game ticks if there is not a snake already in play. The snake is a devastating enemy that can kill Bjorn quickly. The best strategy for the player is to hide, until the snake passess, if the snake is not facing Bjorn then he should either attack the backside of the snake or refresh his health with bugs. This introduces a gameplay element of strategy and turmoil as the player must attempt not the engauge the snake head on while attempting to kill it , as it presence in the game world is a constant threat to Bjorn and his ever decreasing health. 
5.5 Artificial Intelligence
Flightless first and foremost ventures to create a world that is fun and engaging to the player of the game via the vehicle of controlling Bjorn in a light hearted world. Flightless was initially developed with the main protagonist Bjorn consuming the bugs who are non-playable character(npc). Figure 4 showcases the bugs finite state machine where the bug has two states. 

Figure 4
The first state is a general movement where the bug will move on the x axis based on its randomized y and x axis initialization. The second state that the bug has is to flee from Bjorn if it is being attacked. The snake on the other hand is far more complex. The snake currently has four states, as showcased in figure 5, which are to move on x axis, track the player, attack the player and flee from the player. 

Figure 5

Some design decisions that were made after beta testing the game were to remove the ability for the snake to regenerate health by eating bugs, as this made the snake far too difficult to defeat, along with the introduction of the “am I strong enough?” decision found above in figure 5. The question as to whether the snake is strong enough is based on the current health of the snake and that it will not pursue the player if the snake is injured. This acts in conjunction with the visibility test to throttle the snake's ability to completely decimate the player and creates a world where no expert machines exist. Although only a portion of the finite state machine the snake has the ability to track and encroach on the player to attack, but since the snake is not an expert machine it must first see the player before closing the distance and this gives rise to a distinct gameplay element of flanking the snake not only to kill the snake but also to avoid damage induced by the parry.  



5.6 Multi-Threading
This game uses the Pthreads-Win32[2] library from Red Hat Software[3] to offload the drawing routines on to seperate threads. Flightless itself is executed in its own thread followed by a thread to draw the owl, a thread to draw the snake, and five for the each of the worms for a total of 8 threads. Based on player input the threads are also responsible for displaying the health information of each sprite. The rational and technical explanation as to why this game is not using a thread for each sprite type including their update, movement and collision functions is because of the timing and frame rate tracking. As the threads that are used are not synchronized race conditions are created and their ill effects are manifested. Drawing is also a computationally expensive process and what better function to off load into a separate thread. 

6. Menus
The menus of Flightless or rather the transitions in state between play and not play are shown below in the flow chart. 
6.1 Menu Flow

Figure 6

As you can see the ESC key will exit the user from play regardless of whether they are at the loading screen or in play. Once in play the user can exit the game in three ways, which are to reach the end of the level, die, or press esc. Regardless of how they leave the game the user will be presented with the closing screen which shows how long they have been playing and how many bugs they have eaten. 
6.2 keyboard bindings
There are two keyboard hotkey bindings that Flightless uses to convey alternate information to the user. 
SHIFT - F: which will present the user with their current frames per second. 
SHIFT - H: shows the current health of all sprites on the screen.  
7. Assets
Section 7, referred to as the assets section details in great detail the composition of the screens presented to the user along with the game world and the characters found in the game. The breakdown of this section is backgrounds, characters, and non-player characters. 
7.1 Backgrounds
Flightless contains 3 fundamental screens shown to the user which serve as landmarks for the player in the play cycle outlined in section 6. Found in section 6 are the 3 screens for the opening screen, the game world and the closing screen respectively. 
7.1.1 Opening screen
The opening screen serves as an entrance point to the game. The opening screen is composed of two images, a TV[4] and a birds nest[5] with text asking the user to press enter to play. As stated above in section 6, menus, the user also has the choice to exit this screen by pressing the escape key. As I would like the user to play the game I have not written this choice into the opening screen. 

Figure 7
The opening screen, as shown in figure 4, also has the title of the game “Flightless” written into the top left hand corner of the screen. From a thematic perspective the imagery was carefully chosen and combined for two very distinct reasons. One eggs require heat for incubation which can be provided by the cathode ray tube(CRT) inside of the tv. The second reason was that it speaks to the need to leave the nest, were in real life we can see that people won't leave the “nest” or their homes as the next iteration of their favorite show is on. 

7.1.2 Game world
The main background or screen can be seen through the game world. The game world is comprised of 100*100 pixel (px) tiles and a monochromatic background color. The game world itself is 600 px, or 6 tiles, high with the first 400 px dedicated to the background and the last 200 px used for the foreground that the player can freely navigate, in 4 axises, to experience the world. As stated in section 5.2, user interface, this is an intentional design choice used to give scale to the the owl, Bjorn, as his relationship to his environment must be small. As seen in figure 5 the tilemap was designed to seamlessly layer and mesh to each other while using mappy[6]. As a technical note mappy is used to store, read and increment the map drawing it the buffer where it may be blitted each loop through the main game loop  When playing the game the background is just as important as the foreground as both create the illusion of player movement. With that being said Flightless must have as a design choice at least two different tiles per video buffer rendering of the world space. This will not only pull the players eye from Bjorn but it will also enrich the immersion of the player into the game world. 
 
Figure 8
7.1.3 Closing screen
The closing screen is the last chance to interact with the user as they may have clicked the escape key during any place in the flowchart listed in section 6. From a graphics perspective I have chosen to use a black background with red and white text to both thank the user for playing and to display player stats of length of game play session and score. As a sub note I am truly thanking the player for playing and I am hoping that they enjoyed the experience. The owl, Bjorn, has been blended with an image of a moon, photographed by Ednilson Oliveira[7], to create an image that should stick with players after they finish playing. As seen in figure 6, from top to bottom and left to right, we have the title of the game, the level stats of bugs killed and play time, a brief thank you and an image of Bjron. 

Figure 9
7.2 Characters 
Bjorn the owl is a sprite based 2D playable character that is 100px * 100px wide and tall. Bjorn’s task is to survive and reach the end of the level. As seen in below in Figure 7 this is the finished computer rendering of Bjorn. He features a strong black outline, burlap texture mapping for skin, cracked rock texture mapping for feet, a bright yellow beak and photo realistic eyes. The eyes were found via an internet search[8] to which I can find no reference to an artist or any placement of the image on the parent page.

Figure 10
Bjorn is free to navigate in the playable area of the level is contains 2 distinct animations each with a facing or directional modifier. Bjorn’s default or starting position is his profile where contingent on what direction the owl is facing is what animation segment is played for example if Bjorn is to move to the right then we would use the 2nd image on the first line of Figure 11.
Once Bjorn reaches his 5th player input in the same direction he will then begin his walking animation, which is 5th through to the 10th image in the sprite sheet. This will continue in an endless loop, based on player input of course, until the player changes direction where we will start the cycle over again on the second line. 

Figure 11
Of course Bjorn must also engage in some type of fight or flight behaviour and in Flightless it is to fight. Bjorn must eat in order to survive as his travels are taxing. Again Bjorn has a left and a right facing animation for attacking. The player will start out with 3 health, 90 points if you would like to get technical, signified by 3 stone hearts. Every 120 game cycles Bjorn loses a heart and with no hearts it is game over for Bjorn...and the player. As stated in the mechanics section, subsection 5.3: player movement, Bjorn can move north, south, east and west inside of the playable area.
7.3 Non-Player Character
Seemingly benign the npc that is front and center in Flightless is a worm. Shown in figure 9 the worm is a green npc that has seemingly overran the world of Flightless.

Figure 12
Referencing figure 12 we can see that the first row shows the worm's movement animation that is played out per game frame. The second column shows the dying animation that is played when the worm becomes injured. The worm, which there are 5 on the screen at any time, are placed randomly in the player area and all have random speeds. Once the worm collides with Bjorn they will run in an opposite direction from Bjorn. Worms, when injured by Bjorn, will play their “dying” animation and will flee, where if the worm leaves the current view of the view buffer it will respawn. In this way Bjorn must rush to to finish off and dispatch an injured worm as he will not heal himself if he does not eat the worm. As with Bjorn, the worms can move on their pre established x axis, but once set they cannot move on the y axis, but that does not hold true for the snake. 

Enter the snake, the main antagonist found in flightless, the snake is a another 2D sprite that is found in Figure 13. Figure 13 is the bitmap tile map for the snake, which was created by myself. As you can see the snake uses 3 tiles for its left and right movement while we are using 4 tiles for the attack animations. The reason for this is that a snake's motion can achieved with 3 key frames or tiles while an attack ,with a fair bit of fidelity, needed 4 tiles. The design decisions while creating the snake were scale, images and relevance. Firstly the snake was created to be larger than both the worm and the owl as his presence on screen should be a prime and captivating one that can be achieved via scale. The second design decision was the color and look of the snake. I am aware that many snakes are green but green is used as one of the primary colors for the background and rather than making the snake blend in it should stand out but look like it belongs. The snake was also designed for relevance, meaning that the snake not only fits into the game world, both thematically and graphically, but also that it is not arbitrarily added. The snakes addition to the game acts as a method to fulfil the key gameplay elements such as combat and Bjorn’s digging mechanic.  

Figure 13

8. Soundscape
8.1 Music
The music used in Flightless is a song called Hidden Keys: Melo by Dirk Mallwitz[1]. Once the player leaves the opening screen the game soundtrack begins and plays in a loop, where when the song ends it restarts, until the closing screen in reached. The song that we are using has been altered in length as the original song has been clipped to have a new total length of 2 minutes.
8.2 sound effects
Serving as a paint brush for the ears the sound effects in Flightless give context to the actions that the player makes. Flightless uses 5 sound effects. two of which are based on the player attack and one is used to indicate that the player is done playing the game. 
When the player attacks a bug and injures it we use the pop[9] sound effect to complement the visual of the bug splitting in half. If the player attacks the injured bug and kills it we will then play the squish[10] sound effect. The snake on the other hand uses a Whip[11] sound to create a feeling of speed and violence and when the snake is killed Flightless plays the  Redneck Dice Roll[12] sample. The reason why I use the Redneck Dice Roll sample is that, in beta, I found that the player perceived that to be the voice of Bjorn and it helped them personify Bjorn.  The last sound effect/ sample that I use is the Hammering[13] sound effect which is used to fill the void for the times that bjorn is attacking but has not yet reached the threshold for damage to play the above sound effects..All of these sounds were chosen as they are light hearted and kind of gross which contributes to the tone of the game. The games final sound effect is a sound track of people clapping and cheering, which was provided by Yannick Lemieux[14] via SoundBilbe.com[15], is used to thank and congradutalte the player for playing the game. This applause sound effect is played when the player reaches the closing screen, which can be seen in section 7.1.3. 
9. Conclusion
Flightless should be an enjoyable and lighthearted experience, where a player can easily pass the game with minimal effort...if they can engage the snake in a speedy fashion. Flightless has been developed with a heardcore gamer in mind as well where they can push hard to get a higher score by anticipating the bugs and snakes movement and spamming their keyboard. Although this design document is not written in stone it should serve as a guide to steer other team members, if I had any, to a similar end result. As a final note I feel that Flightless has acted like a good foundational exercise in game development and I would have had more in game graphics, sound tracks, an increased and more diverse number of levels each with their own specific climates and weather patterns and a richer parallax scrolling effect for the backgrounds.  The reason for the lack of the features listed above is not due only to the limit of the size of the submission, 50Mb, but also due to time constraints. I love developing games and I am passionate about not only the process but the finished product and I could, in all honesty, work on bringing my visions to life through the vehicle of games

References
[1]Mallwitz, D. (2015, July 17). Hidden keys: Melo (FREE DOWNLOAD!). Retrieved July 31, 2015, from https://soundcloud.com/soundset-mm/hidden-keys-melo
[2]Barney, B. (2015, August 13). POSIX Threads Programming. Retrieved September 28, 2015, from https://computing.llnl.gov/tutorials/pthreads/
[3]RedHat. (2015). Retrieved September 28, 2015, from http://www.redhat.com/en
[4] Clifford, M. (2011, August 1). Retrieved August 1, 2015, from http://www.melclifford.com/wp-content/uploads/2011/08/TV-rabbit-ears1.jpg
[5]Golden, E. (2010, April 15). The last door down the hall: Bird Nest Freebies. Retrieved July 30, 2015, from http://thelastdoordownthehall.blogspot.ca/2010/04/bird-nest-freebies.html
[6]Mappy Tile Map Editor. (n.d.). Retrieved August 28, 2015, from http://www.tilemap.co.uk/mappy.php
[7]Oliveira, E. (2012, August 31). Blue Moon image. Retrieved August 28, 2015, from http://d1jqu7g1y74ds1.cloudfront.net/wp-content/uploads/2012/09/lua03.jpg
[8]Snowy Owl Eyes. (n.d.). Retrieved July 31, 2015, from http://indulgy.com/post/XlS7QaeJF1/snowy-owl-eyes
[9]Pop sound by deraj. (2013, October 14). Retrieved August 10, 2015, from https://freesound.org/people/deraj/sounds/202230/
[10]Koenig, M. (2009, June 6). SoundBible.com. Retrieved September 2, 2015, from http://soundbible.com/511-Squish-1.html
[11]Koenig, M. (2011, April 9). SoundBible.com ~ Whip Sound. Retrieved September 20, 2015, from http://soundbible.com/1150-Whip.html
[12]Koenig, M. (2009, May 11). SoundBible.com~Redneck Rolls Dice Sounds. Retrieved September 26, 2015, from http://soundbible.com/189-Redneck-Rolls-Dice.html
[13]Redfern, L. (2001, October 15). SoundBible.com ~ Hammering Sound. Retrieved September 26, 2015, from http://soundbible.com/2082-Hammering.html
[14]Lemieux, Y. (2012, October 1). SoundBible.com. Retrieved August 15, 2015, from http://soundbible.com/1964-Small-Crowd-Applause.html
[15]SoundBible.com. (n.d.). Retrieved August 16, 2015, from http://soundbible.com/