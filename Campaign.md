## Tutorial Levels
In these levels the player will be introduced to many (though not all) of the concepts in the game.  The story progression here is that the players are on a guest network (which is why at first they are only able to attack another PC and a switch).  They slowly progress toward the company's production network, which happens in the Tutorial_Final stage when they pass the firewall.
### Tutorial 1
Concepts introduced: Basic attacks
Objective: The switch
In this level the player starts with the PC on the right hand side. In order to complete this level, the player must take the switch.  However, the starting PC lacks the packet capacity to take the switch alone, so the player must first take the other PC.  Once the player controls both PCs, they will be able to take the switch by attacking it with both PCs at the same time. 
![Tutorial_1](https://i.imgur.com/xyGDx9g.png)
### Tutorial 2
Concepts introduced: VLANs, servers and upgrades
Objective: The larger server
In this level, the objective has a much higher packet max, making it a much more difficult target.  Given that switches and servers can't attack, the only two devices the player will be able to attack with are the two PCs, which can be seen to be insufficient for the task.  Using in-level upgrades, however, the player should be able to get both PCs to a max packet count of 25.  Given that the objective server has the slowest speed, a combination of being able to have as many packets (that is 50, between the two PCs having 25 as their max after upgrade) and a faster speed should allow the player to take the objective.  Also introduced in this level is the concept of VLANs.  While the player's packet will be able to cross the switch to hit the other PC, the player will not be able to attack either of the servers until they've gained control of the switch.
![Tutorial_2](https://i.imgur.com/epAxAug.png)
### Tutorial 3
Concepts introduced: Routers
Objective: The router
Here I began indicating which switch needs to be controlled to access which VLANs (for clarity's sake).  At first glance, one might think that it should be a quick matter of taking the router.  The max packet values on the given PCs are greater than that of the router.  Additionally, the second switch need not even be taken in order to take the other PC.  However, once the players attempt to attack the router, they'll note that their packets move slower (as per the special ability of the router).  The player would first need to get the server to do some upgrades on their PCs to maintain a properly sustained attack against the router.
![Tutorial_3](https://i.imgur.com/eWZcsQq.png)
### Tutorial Final
Concepts introduced: Firewalls, Incident Response
Objective: Two servers