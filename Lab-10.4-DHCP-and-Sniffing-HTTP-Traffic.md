### Summary
Today we used Packet Tracer to simulate using sniffers in a system of networks, reviewing their functionality and learning how to implement DHCP into a network.

***
### Commands / Instructions
* In the CLI tab of the router, to enter config mode enter "enable" then "config terminal"
* Used the "ip dhcp excluded-address [ip address]" and "ip dhcp excluded-address [ip address start] [ip address end]" command in order to have the DHCP exclude certain specific ip addresses or a series of ip addresses from being used in the network.
* Used the command "ip dhcp pool [pool name]" to give the DHCP pool an identifier/name, this will also open the dhcp config.
* When in the dhcp config mode we used the command "network [network address] [subnet mask]" to chose the network that we want to be a part of the DHCP 
  * Then we used the "default-router [ip address]" command to define the default gateway in that network
* Then we can exit the dhcp config and use this command in admin mode "show ip dhcp pool" in order to show the router's dhcp pool data in regards to the ips that are in it.
* Used the ping / PDU command / tool in order to test the functionality of the system.

***
### Troubleshooting
* Forgot to clear the data that was already in the sniffers when I went to do the rest of the lab and didn't realize until I went to go collect information from them
  * Due to this, I replaced the sniffers, but I accidently deleted my PCs in the process and the undo button wouldn't work, meaning that I would have to restart the entire lab in order to get back to where I was...
* I decided to take a break after that and come back with a fresh mind.

***
### Questions / Reflection
* To set up sniffers on Packet Tracer, you have to place them from the end devices, where they are the last devices in the tab.
* Place two sniffers between a switch and router on the network and link them together with copper crossover, and link them to the rest of the system with copper straight through.
  * Two sniffers allow you to see request and replies in your system rather than one or another
* Then, going into each sniffers GUI tab, you have to make sure their ports they are sniffing are the ports that are into your system, your switch and router.
* Next you have to set the filters of the sniffers, so they only sniff for certain types of packets.
  * This can be done in the GUI tab as well, you have to click the filters button at the bottom, then you can click "show all/none" to clear what filters are already selected  and select the ones you want manually.
* Next, it is important to clear the data already sniffed by the sniffers so you can get only new information with your filters and easily review how much you were able to sniff.

* Legitimate reasons why a company might want to set up sniffers could be as follows:
  * The company wants to make sure all the packets in their system are legit and not suspicious, tracking down a problem if one arises
  * In order to check the efficiency of their system, allowing to see the flow of packets and making sure everything is taking the fastest routes and not getting stuck, among other optimization and functionality capabilities.