## **What was this lab**

This lab was a how-to on creating subnets across multiple routers and how to configure them.

## **Commands**

`no sh`

`no sh` or `no shutdown` is a packet tracer command (not sure if it's a command in the real world) that allows you to force a port to recognize that it needs to do work and transmit and receive information.


`IP address` 

Pretty sure this is a packet tracer-only command (prove me wrong someone). The command allows you to set the IP and subnet mask for a connection through the CLI. It works like this: `ip address <ip address> <subnet mask>`

## **Issues**

Holy cow this lab. Setting up the individual subnets was easy enough, just set a default gateway and then assign IPs. 

The first issue I had was when I was configuring the connections between the routers. Originally I was only following the screenshot provided by the lab assignment and I had no idea what I needed to do to connect the serial cables. However, from one of the previous labs, I remembered that you could install modules into the image on the route, so I was going to guess and check looking for anything that gave me Se 0/1/0 since I could read that from the image. I guessed the correct module on my first try. 

The second issue was that I could not get the router lights to go green after connecting them. After attempting to use `no sh` all I got was the routers telling me that they were in a down state. I'm not sure if I assigned IPs to the serial ports yet but I don't believe I did. After a quick Google search on "how to connect routers in packet tracer," I found that I had to assign IP addresses and set them both with no shutdown. The first will say that it is down but the second will say that it is up and a connection will be made. 

The third issue I had was that while I could ping the default gateway, I could not ping other subnets. This is where I yielded and watched the video. The video revealed that I was using the wrong cable (I think). I was using the serial DTE cable while the video was using the serial DCE cable, not sure what the difference is yet. The first thing I missed was the fact that I needed to set up the clock rate manually. In addition, instead of doing `no sh` in CLI, there is a checkbox in the upper right-hand corner that you can check to set the connection to `on`. The second thing I missed was that I had to set a broadcast in the RIP section in routing. I'm making a wild guess as to whether I set a broadcast address in the RIP section but I'm not sure. I'm also not sure as to why it can be the same address in every router.
