### Summary
Today we sent packets between our neighbors and read the [[MAC address]]es on both machines to check for consistency.

***
### Commands
* "ipconfig /all" to find our MAC addresses and find our [[ip address]]es
* "ping" allowed us to send packets to an ip address, and with [[Wireshark]] we could see the packets we were sending and receiving

***
### Troubleshooting
* My computer was running very slowly and with lots of buffers so I had to unplug and re-plug it for 5 seconds, which fixed the problem, and in future labs I will likely do this before I turn on my machine so I don't have to deal with it at all.

***
### Questions/Reflection
* [[ARP]] is a tool computers use to find the MAC address of other computers on its [[LAN]] network, specifically by sending a broadcast to every machine in the network with a specific IP address attached that you want the MAC address from
* We can see the network traffic through Wireshark