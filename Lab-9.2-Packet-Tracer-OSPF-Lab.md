### Summary
Today we used Packet Tracer to simulate creating a system of networks and configure OSPFv2 on different routers, allowing the various networks to communicate with each other.

***
### Commands / Instructions
* To enter config mode enter "enable" then "config terminal"
* While in config mode, used the "router ospf 1" command in order to enter "router config mode".
* While in "router config mode," used the command "network [directly connected network id] [wildcard mask] area [area number]" to denote which directly connected networks to advertise, to the nearby routers.
* In admin mode, used the "show ip ospf neighbor" command to see the OSPF neighbors, who are receiving that router's advertizements.
* Used the "show ip route ospf" command to see which routes are functional on the ospf network and how fast the packets can get there.
* Used the "show ip ospf 1" command to see the data associated with the ospf network from that router.
* Used the ping / PDU command / tool in order to test the functionality of the system.

***
### Troubleshooting
* N/A

***
### Questions / Reflection
* Interesting lab introducing the concept of OSPF which I could see myself using in the future. It seems like a much better alternative to static routes as you have to input much less information, and the system regulates itself, only having to add new information when you add new networks to the system, or replace a router.