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

***
### How are Routing Tables Built?
* Direct Connection: Automatically added to table
* Static:
  * Network admins can type them into the router configuration
  * e.g.: ip route 192.168.4.0 255.255.255.0 192.168.3.2 FA0/1
  * Does not scale well – Imagine having to do that for 100’s of networks on
dozens of routers!
* Dynamic:
  * Use protocols so that the routers can send routing table information to
their neighbors! More on this later

***
<img width="1012" height="570" alt="{FFA522ED-8706-410B-824D-DB3F178CAA6C}" src="https://github.com/user-attachments/assets/07a2be77-fb14-45cd-860c-9f38b5b6b276" />
