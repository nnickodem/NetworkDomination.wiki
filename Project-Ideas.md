### Master Packets
Instead of creating many packets, have each team (with its own object), contain a master packet which will hold the stats (such as stealth) for that type in the game, and then reference the master packet.

Animation github: https://github.com/LazoCoder/Playground-for-Java-Graphics

Game ideas:

-Spoofing

-VPN

-Attacks?

-ACL

-MAC filtering

-show 2 lanes per ethernet connection so it is easy to see what goes both ways?

-corners of router/switches/etc gain upgrade icons on upgrade such as fire symbol for software firewall?

Back-end ideas:

draw level from 2d-array, store in text file as such

### Handler
Needs a function that checks the stealth value of each object.  On levels where there are alarms that will trigger an incident response and for bypassing a firewall's ability to intercept packets, the handler (which manages the attacking aspect) needs to check the stealth values of the packets.

### Speed
Devices should have three different speed levels: 5, 4, 3 with 5 being the slowest.
The game could tick five times per second.  Slower devices, speed 5, would generate a new packet every second (tick_value % speed == 0)
Having these three speeds would enable slight advantage, without breaking the game.  The fastest speed will be almost, but not quite, twice as fast as the slowest.
The attack speed could be 2.  This means that even with the fastest device, attacking would slowly deplete resources (making the max_packet value have a purpose).
### Max packet values
I was thinking 10, 15, and 25
An average device would take 15 seconds to fill up from depletion, assuming it's not actively attacking.
While this does sound slow, keep in mind that the goal of the game is to control several devices.  Also, a fully upgraded average device would only take 10 seconds to fill up.
### In-Level Currency
Servers with 25 capacity (or more?) once they get max capacity over full capacity, they generate an in-level currency point.

## Device Types
### Routers
Packets should be able to cross without stopping at, but are slowed if the packets don't belong the same person that owns the router.