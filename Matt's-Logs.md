User Story #1: As a player, I would like a title screen to choose different options, so that I could access settings and levels. 

Confirmation: When the program starts up, the player will have a title screen visible to them with the option of selecting play game, options, load game, and exit.

Estimation: 1 Week


User Story #2: As a player I'd like to see a variety of distinct levels to keep the game interesting, longer.

Confirmation: There will be a level progression system as the player completes a level. The game will start with a tutorial level which has the base layout of how the levels will work.


Estimation: 2 Weeks

# 2/4/2019 Log
## What I worked on?
I have designed the base framework for the tutorial level design, incorporated the pictures representing each type of device, fixed a bug for closing out of the program, and created a function for scaling the size of an image when put into the level. I also designed a base main menu screen.
## What will I work on?
I will continue to design the tutorial level so we can have a base framework for implementing the logic of the actual game.
## Is anything blocking me?
Nothing is currently blocking me with designing the GUI.
## Percentage chance that we will finish on time?
50%

# 2/6/2019 Log
## What I worked on?
I successfully translated the code I wrote for the layoutmanager GUI interface. I switched it from using GridBagConstraints and GridBagLayout to use a custom layout which incorporates coordinates to make it easier for animation to work.
## What will I work on?
I will continue to work on the tutorial level design so we can have a base framework of the game. This includes onclick listeners for the objects, connecting the objects with lines, etc..
## Is anything blocking me?
Nothing is currently blocking me with designing the GUI
## Percentage chance that we will finish on time?
50%

# 2/8/2019 Log
## What I worked on?
I created a base template for an onClick listener for the network device images. The buttons on the panel will be linked to the animation functions for our project.
## What will I work on?
I will continue to work on the tutorial level design so we have a base idea of how the game will work. I will design the level in a way where it looks good for the user that is playing the level.
## Is anything blocking me?
Nothing is currently blocking me with designing the GUI.
## Percentage chance that we will finish on time?
50%

# 2/11/2019 Log
## What I worked on?
I cleaned up how the onClick Listener works and added a split panel to the jpanel which allows for upgrade buttons and packet animation buttons.
## What will I work on?
I will work on further completing the first tutorial level and implement a key listener when the user hits the escape key to show a pop up jpanel.
## Is anything blocking me?
Nothing is currently blocking me with designing the GUI.
## Percentage chance that we will finish on time?
35%

# 2/13/2019
## What I worked on?
I created the keyboard listener for creating a pop up menu for a pause menu when you hit the escape button. The panel has 3 buttons for exiting the game, returning to the main menu, and saving the game.
## What will I work on?
I will work on converting my level to the dynamic level generator.
## Is anything blocking me?
Nothing is currently blocking me with converting my level dynamically.
## Percentage chance that we will finish on time?
40% 

# 2/15/2019
## What I worked on?
I merged my code with Nathan's dynamic level loader and added a different functionality to the side panel with the upgrade and level buttons. The buttons are now disabled/enabled depending on what device you click.
## What will I work on?
I am going to comment the function with my code, disable the botnet packet from the switch, and play around with the team feature to make sure when someone selects a device, they actually own it.
## Is there anything blocking me?
Nothing is currently blocking me with my changes.
## Percentage chance that we will finish on time?
70%

# 2/18/2019
## What I worked on?
I integrated my code with Nathan's dynamic level loader and added functionality for sending packets from only your team's selected devices.
## What will I work on?
I will clean up my code and finish integrating it with everybody else's changes.
## Is there anything blocking me?
Nothing is currently blocking me with my changes.
## Percentage chance that we will finish on time?
70%

# Sprint 2 User Stories
User Story #1: As a player, I would like each network device to be able to send unique types of packets and only be able to send packets from my team's devices so that each network device has a unique purpose in the full game.

Confirmation: When any given device is selected, the appropriate buttons are enabled for sending packets. 

Estimation: 1 week

User Story #2: As a player I want visible amount of packets next to each device and a score on the top of the page with my total points for the level so that so that I can keep track of my score and how many packets are currently at each device and how many are stored. 

Confirmation: There will be a global score at the top of the level screen. Also, next to each network device there will be an indicator as to how many packets are currently at the device and how many are currently stored at the device.

Estimation: 1 Week

User Story #3: As a player, I want to be able to select a device and then select the target device that I want to send packets to so I can choose the specific device I want to send it to. 

Confirmation: The user will be able to select the target device that the currently selected network device will send the required packets to.

Estimation: 1 week