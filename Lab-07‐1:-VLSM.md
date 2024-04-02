## **What was this lab**

This lab was a more complex version of what we did with [[Lab 06‐2: Classful Subnetting]] but was generally the same. Build a network, subnet the network, and have packets go across a RIP tunnel.

## **Commands**
### Packet Tracer specific
`end`

goes to the root shell of CLI from whatever layer you were on

`configure terminal`

Logs the user into Global Configuration mode

`router rip`

Enables a Routing Information Protocol (RIP) routing process, which places you in router configuration mode

`version 2`

Configures the software to receive and send only RIP version 2 packets (must be in the RIP config layer)

`show ip route`

Displays the current state of the IP routing of all known routes that are either statically configured or learned dynamically through a routing protocol

`show ip rip database` 

Displays the contents of the RIP routing database

## **Issues**

The first issue I faced was just a simple issue of that while Gig 0/0/2 shows up in the routers config, it does not show up as a port when trying to connect a cable to it. To solve this, add a FastEthernet module (GLC Module) to the preinstalled sections. 

![image](https://github.com/LeoB1um/NET-150-notes/assets/143550009/8fc7908c-36a6-40d4-9021-193c1ce3ae0e)

The second issue I had was with RIP connections. It took me a while to figure out what was causing the problems. I'm pretty sure that the issue was that my network was trying to RIP in version 1 not version 2, since changing the version in CLI fixed the non connection issue between routers. 

## **Lab Specific Questions**

### What gave you the most difficulty?

The gosh darn RIP routing and its inconsistincesies with packet tracer. In addition I think it is the most annoying thing to configure in PT.

### What lessons learned do you wish to carry forward?

There is always a solution to a problem, don't give up until you have tried everything that you could possibly do, and even then, try again. If you fail to find an answer, you may have A) not looked hard enough or B) are looking for the wrong thing.