# Technical Rundown

Having a description on the Technical side of the project helps aid us in our development of Scripts for AI Behaviour, Player Interaction, Shaders and so-on. This section is dedicated to giving basic descriptions of more technical aspects of our project.

The majority of the code, as well as all of this section, has been written and compiled by _**Simon Joshua Roach.**_

## Non-Playable Character (NPC) Behaviour & Artificial Intelligence (AI)

The main NPC that will exist within Penguin is the omnipresent "nightguard" who will be patrolling the Store at nighttime. The Guard will have three major behavioural scripts which will decide his behaviour, these being the "Aware", "Unaware" and "Unaware2". At the start of each level, the Guard will start on the "Unaware" behaviour. The Guard will walk along a set path and will have a slow speed. The guard's radius for detecting sound in this state will also have a lower multiple.  If the player makes a sound large enough for the Guard to hear it or the player's detection box is within the Guard's vision cone, the Guard will switch to "Aware" behaviour, and start to chase the player. Whilst in Aware mode the Guard is faster than the Penguin, putting emphasis on outsmarting, rather than outrunning. 

If the player is a certain distance away from the Guard, the Guard will move along the path back towards the player in an attempt to keep the tension high. This is only done when the Guard is very far away from the player, as strategic movement is encouraged through the design of the game and making the Guard erratic would disservice this design philosophy. Several elements of the guards a.i can be tweaked to increase difficulty, such as the vision, hearing and speed. However, until balance testing is completed at the later stages of development, it is impossible to know what exact values will be needed at this point in time.

By programming the Guard to be faster than the Penguin, it also will lower the intelligence needed by the A.I. This ensures that the encounters with the Guard will be quick, as the Guard will either catch the Penguin, or the player will escape, ending the encounter. The main way the player will escape is through strategic "Choke Points" in which the player will be able to fit through but the Guard won't. These chokepoints are specifically flagged, and when the night guard collides with one, it will return him to an "Unaware" state. This can potentially be improved in later builds by adding an additional animation and sound effect, to make it seem like the Guard is more organically giving up the chase. 

"Aware 2" is very similar to the initial aware script with the difference that the night guard has more aggressive movements and an altered path. This behaviour initiates after the player has 2 or more encounters with the Guard and escapes. In later levels, the Guard will also default to this state. Aware 2 exists to make the game have more tension after repeated encounters with the Guard, this will keep the experience fresh, and stop the game getting boring. 

Another potential addition to the NPC's A.I. is changing the size of its detection radius depending on the light level, however, at this point in time, it is a stretch goal, and not part of the core gameplay.

Information Compiled by _**Simon Joshua Roach**_