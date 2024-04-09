## **What was this lab**

A quick dive into what router on a stick is.

## **Commands**

`config t`

`interface FastEthernet0/0.10`

`no encapsulation dot1Q <VLAN number> native`

`encapsulation dot1Q <VLAN number>`

`ip address <default gateway of VLAN> <subnet mask of VLAN`

I wish I could explain all of the ones after config t but I cant really as I don't know enough about them yet

## **Issues**

just command confusion

## **Lab Specific Questions/how to**

Go into your router, find the VLAN database settings and input the same information as what you configured in your switches(or vice versa). Then subdivide your port that you are using so that it knows where to send all the information (bit confused on this part)
