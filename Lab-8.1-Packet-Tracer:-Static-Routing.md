### Summary
Today we used Packet Tracer to simulate configuring static routing tables of different routers to allow a system to function.

***
### Commands / Instructions
* Used the "show ip route" command in the router in order to view the router's IP routing table.
* To enter config mode enter "enable" then "config terminal"
* Used the "[router name] (config)#ip route [network address] [subnet mask] [next hop ip address]" in order to create a route in the routers static routing table.
* Used the ping / PDU command / tool in order to test the functionality of the system.

***
### Troubleshooting
* Proxmox's internet connection is currently down, but it didn't effect this lab.

***
### Questions / Reflection
* This was a good introduction for me into static routing and routing as a whole, as I learn much better when I hear it, read it, and apply it, rather than just some of those options.
* I did end up getting lost a bit during the lab because I didn't fully understand how the "ip route" command worked, here's a brief run down:
  * You must write down each other network that isn't directly connected to the machine, specifically:
  * using the network address, followed by 
  * the addresses subnet, ie. 255.255.255.0, 
  * then show what the next hop IP address is, ie. where should I send the packet to next?