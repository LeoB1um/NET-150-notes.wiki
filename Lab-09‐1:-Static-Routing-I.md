## **What was this lab**

This lab was an introduction to static routing.

## **Commands**

`ip route`

has the prerequisite that you have done the `config terminal` command first. `ip route` is a command used in CLI that allows you to set routes for specific locations on your network. The full syntax for the command is `ip route <dest. subnet> <subnet mask> <next hop>`

`enable` 

this command allows you to access the first layer in the CLI 

`config terminal`

has the prerequisite that you have done the `enable` command first your CLI should look like this (before doing) `<router name>#`. This command allows you to add/remove routes in your routers memory thru CLI

## Lab specific questions
### how to create static route?

**CLI method**
1. open your router gui
2. find your CLI
3. press `enter` until you see `<router name>>` (the extra '>' is intentional)
4. type `enable`, press `enter`
5. type `config terminal`, press `enter`
6. type `ip route <dest. subnet> <subnet mask> <next hop>`, press `enter`

**GUI method**
1. open your router GUI
2. go to the config tab
3. find `static` under the routing section
4. fill in the following information in the screenshot

![image](https://github.com/LeoB1um/NET-150-notes/assets/143550009/0f6efd19-8a45-4bfd-8666-0081af2c4c97)

> - network: the network id of the vlan you are trying to reach
> - the subnet mask of said network 
> - the next IP your packet will go to

5. press the `add` button