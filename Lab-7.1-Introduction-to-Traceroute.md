### Summary
Today we used Wireshark in the Windows VM to understand how the traceroute command works.

***
### Commands / Instructions
* Traceroute ([[tracert]] [ip address]) command was used to review functionality in a system, specifically in this lab, it was also used to understand how the command works.
* Ping [ip address] was used to send a packet to a specific ip address and receive a response, also being used to see functionality, additionally in this lab, in combination with Wireshark it was used to see how many hops the packet was allocated to get to the destination, Time-to-Live (TTL).

***
### Troubleshooting
* Had updated [[Wireshark]] causing the settings to be reset and be reconfigured to search the right network, for this lab, we were searching over ethernet.

***
### Questions / Reflection
* Got to understand how the traceroute command works specifically. Using the TTL tool to only allow the packet to travel a certain number of hops before it either makes it to its destination or the router it reached sends an error back. Then it increases the TTL by 1 hop allowing it to go 1 router further, then continuing the process.