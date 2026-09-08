### Summary
Today we learned about [ARP] and tested its functionality using the ping command in Kali, then reading the results through [Wireshark]. 

***
### Commands
Used the ping command, and a new command on Kali: "sudo ip -s -s neigh flush all" which cleared the ARP cache and required a password to use.

***
### Troubleshooting
* Had trouble using the "sudo ip -s -s neigh flush all" command at first and required several attempts, and even forgot to at one point requiring a redo of a step.
* Learned that I was mistakenly thinking that the Default Gateway's MAC address was my machine's MAC address, which caused a ton of confusion.

***
### Questions
* You can dump the ARP cache on Linux using the "sudo ip -s -s neigh flush all" command in the terminal
* **Reflection:** This exercise, while giving me a better understanding of the ARP system in a LAN environment, it also enlightened me to a major flaw in how I was doing labs in the past; using the wrong MAC ID.