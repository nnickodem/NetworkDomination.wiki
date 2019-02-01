## Network Devices
The types of devices that will compromise each level.
### Computer
This is the primary device for generating packets, and the most numerous device on the network.  The player will start every level with a single computer.  
Creates all types of packets.
### Switch
The logical barrier between VLANs.  Until the switch is controlled, packets can not pass through it to some connected devices.  
Can only use Botnet Malware packets.
### Router
The logical barrier between subnets.  All devices sending attacks across a router they do not control have their attack speed reduced from 2 to 4.  
Can send Botnet Malware and ICMP packets.
### Server
Large storage devices, usually with a much higher max packet count.  CAN NOT ATTACK.  Once taken, for every number of packets equal to the max packet value sent to it, it generates one upgrade point for the level to be used by the player (to upgrade devices on map).
Can not send out any packets.
### Firewall
Defensive device.  Depending on packet upgrade level, the firewall drops every 2nd, 3rd, or 4th packet until it is taken.  A firewall is a type of router, and so also slows the attack speed of devices trying to attack across it.  
Can not send out any type of packets.

## Packets
The types of attacks that can sent out to control devices.  Note: only PCs can use Crypto-Jacking packets.
### Botnet Malware
The standard type of packet to use in attacks.  Botnet malware packets are used to take over other devices.
### ICMP
Used to discover hidden devices on the network.
### Crypto-Jacking
Can only be sent out by PCs.  Can only be used on devices already taken over by Botnet Malware.  Once a device has been converted to a crypto-mining device, it can do nothing else (routers no longer slow enemy packets, firewalls no longer drop enemy packets, and the device can not perform any type of attack).  
### SYN-Flood
This is a defensive packet that can not be used to take over other devices.  However, for every packet subtracted from the host device, two of these are sent out, and can be used to cause collisions on the ethernet connections.