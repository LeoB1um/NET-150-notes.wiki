## **What was this lab**

This lab was an in-depth look into how ARP requests function on layer 2.

## **Commands**

`netsh interface ip delete arpcache` or `arp -d`

This command clears your workstation's internal ARP cache. The ARP cache is where IP's are stored when they are resolved with a MAC address

`ping`

This command is used to speak to one specific node on a network given you know its IP address. The syntax is `ping <IP address>`

## **Issues**

The first minor issue I had was looking through the massive amount of ARP requests that came through when I cleared the ARP cache. 

I am also a bit confused about when we were supposed to ping 8.8.8.8. I didn't get anything in the ARP packets. I did get ICMP packets.

## **Lab Specific Questions**

### How to clear ARP cache in Linux

you can use 
- `ip -s -s neigh flush all`
- `ip neighbour flush all`

### How to dump ARP cache in Windows

You can do
- `arp -d <specific IP address>`
- `netsh interface ip delete arpcache`
