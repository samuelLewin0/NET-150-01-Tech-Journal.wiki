## What is routing?

***
<img width="1186" height="557" alt="{008CDDB3-B391-4D96-AAD6-546DACC82E6B}" src="https://github.com/user-attachments/assets/b37c5ce0-b1ac-4bbe-8e82-2a229876b466" />

***
### What are Routing Tables?

* At a minimum, router tables need to have:
  * Network Address: The address of a network
  * Subnet Mask: The subnet mask for that network – so it knows how many bits are in the Net ID
  * Next Hop: IP address of a neighboring router it can send the packet it to to reach the network
  * Interface: Which of the routers own physical interfaces it can send the packet out of to reach the Next Hop
* May also contain other data like distance (how many hops to the network) and preference if there are more than one entries for same route

* Routers can also add a “Default Route” to their table
* This route will be used by default if the destination network is not in the table
* This is commonly used to send all Internet traffic to ISP
* That way, routers on a network like Champlain only need to know the internal Champlain network addresses
* All other network can be sent to the ISP