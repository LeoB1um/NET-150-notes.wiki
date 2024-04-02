## **What was this lab**
This lab was a basic introduction to finding MAC addresses of destinations and returns by analyzing ICMP packets in Wireshark.
 
## **Commands**

Ping

This command is used to speak to one specific node on a network given you know its IP address. The syntax is `ping <IP address>`

## **Issues**

The only issue I had was misreading a question and getting confused about why I couldn't find any ICMP packets only then to realize that I was supposed to use ping for both sections. Otherwise nothing challenging so far.

## **Lab Specific Questions**

### What is a MAC address and what are its components?

A MAC address is a unique identifier linked to every network device to give a permanent unique ID to that device. It is comprised of 6 segments of 2-digit hexadecimal. `EX:` `ff:ff:ff:ff:ff:ff`

### How to get a MAC address.

MAC addresses come preinstalled by the manufacturer 

### What is Wireshark and how to use it? 

Wireshark is a free open-source packet analyzer. To use it you simply need to download it from their website and run it. Once the program is running you just need to select the network your connected to or any network with a weird squiggly line next to its name

![image](https://github.com/LeoB1um/NET-150-notes/assets/143550009/d1a48c97-a3b7-43e7-9633-12412176c9f6)

Once you select that interface, Wireshark will immediately start collecting packets and saving them in temporary storage until you permanently save or delete them. 

### How to find a protocol in Wireshark.

Wireshark has a handy search bar allowing you to search for packets based on protocol or IP address.

![image](https://github.com/LeoB1um/NET-150-notes/assets/143550009/c66b08c5-b2c1-4061-9445-20acef64c6d6)


