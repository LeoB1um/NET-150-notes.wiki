## **What was this lab**

This lab was a basic lusterless setup of VLANs in packet tracer.

## **Commands**

`switchport mode trunk`

Changes the current selected port to trunk mode

(there were other commands but I did it through the GUI and it cause the command strings to be broken up weirdly)

## **Issues**

None

## **Lab Specific Questions**
### How to create VLANs on a switch

I wish i could explain this through CLI but I cant yet.

The way I did it was by 
1) going to the switch
2) going to the config tab in the switch menu (by double clicking the switch)
3) finding the `VLAN database` tab and clicking on that
4) going to the VLAN number box and inputting a number
5) going to the VLAN name box and giving a text string that I wanted my VLAN to be called
6) clicking the `ADD` button 
7) repeat steps 4 - 6 for more VLANs



### How to configure a port for access mode 

1) going to the switch
2) going to the config tab in the switch menu (by double clicking the switch)
3) finding the interface section and click on the interface you want to change
4) find the drop down menu that will either say `trunk` or `access` on it
5) select `access` if not already selected
6) done

### How to configure a port for Trunk mode

1) going to the switch
2) going to the config tab in the switch menu (by double clicking the switch)
3) finding the interface section and click on the interface you want to change
4) find the drop down menu that will either say `trunk` or `access` on it
5) select `Trunk` if not already selected
6) done

### THING OF NOTE 

The different VLANS should be on different networks. For example, if you have VLAN 10, all the PCs on that VLAN should be on the 192.168.1.0 network. It doesnt matter if they are on different switches. Every system on VLAN 10 should have a 192.168.1.* ip. Default gateways are not required.
