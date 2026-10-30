### Summary
Today we used Packet Tracer to simulate creating a system of networks and configure static routing tables of different routers in that network to allow it to function.

***
### Commands / Instructions
* Used the "show ip route" command in the router in order to view the router's IP routing table.
* To enter config mode enter "enable" then "config terminal"
* Used the "[router name] (config)#ip route [network address] [subnet mask] [next hop ip address]" in order to create a route in the routers static routing table.
* Used the ping / PDU command / tool in order to test the functionality of the system.

***
### Troubleshooting
* Accidently inputted the wrong network address into one of the static routes and had use the simulation tool to find where the packet errored.
* Fortunately the fix was easy, as I had simply forgot to change the network address from the last route on the East Router. 
* I was able to input a new static route to the table, and it quickly began to work.

***
### Questions / Reflection
* This was a good review for me on creating static routes, and I am now wondering how this can be optimized and automated and am excited to see where this goes in the future.