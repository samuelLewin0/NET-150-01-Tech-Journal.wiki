### Summary
Today we used Packet Tracer to simulate creating VLANs inside a network of switches and PCs.

***
### Commands / Instructions
* Inside the config menu of the switch we added VLANs by going to the "VLAN Database" inputting a VLAN Number and Name and clicking add.
  * Then for each port, you have to change the VLAN to the number that you set in the database. Meaning you have to wire the PCs of the VLAN to its associated port.
  * Additionally, to hook it up to other switches you have to go the gigabit ethernet ports and swap them to "Trunk" mode and assign which VLANs will be communicating between the switches.
* Used the ping / PDU command / tool in order to test the functionality of the system.

***
### Troubleshooting
* N/A

***
### Questions / Reflection
* VLANs seem to be a nice way to have subnets without having to have several switches all representing their own subnets, though this produces a more complex system which may be a hindrance when troubleshooting and when problems arise.