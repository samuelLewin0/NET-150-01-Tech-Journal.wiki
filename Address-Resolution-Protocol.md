## What is the Address Resolution Protocol (ARP)?

***
A machine will only know a computers [[IP address]] or hostname, but NICs will only pick up packets with their [[MAC address]]
* The machine will send a broadcast to all machines on the [[LAN]] with all F's in the MAC address asking for the MAC address of IP or hostname they have.
* Only the computer with the right IP will decide to keep the broadcast and respond, where every other computer on the system with a different IP will throw it out.

***
### ARP Analogy:
* So how do you deliver to 124 Chauncey St, 05401?
* It is the equivalent of asking all homes in the 05401 zip code
which one is 124 Chauncey St.
* However, this may be inefficient

***
### What is the ARP Cache?

* Operating Systems use ARP Cache to store the MAC address of recently resolved IP addresses
* 'Arp' command will show info on the cache

***
### ARP and Default Gateway
* The systems sends an ARP request to the Default Gateway
* The Layer 2 Header (Source and Destination MAC) are always
addressed for direct NIC-to-NIC communication
* So even if the packet is intended for Google, the destination
MAC will always be the next NIC
* As a packet crosses networks - the Layer 3 Header (IP) stays
the same but
* The Layer 2 Header (MAC) is re-written as it crosses each
router

***
### ARP and “Broadcast Domains”
* So, if systems need to ARP broadcast whenever they want to talk to a new system on the same network - how large can those networks be?
* Think of the zipcode example - if we have to ask all houses in 05401 who is 124 Chauncey - we may want to limit the number of houses in 05401!
* Same with networks...
* On modern networks, ARP and other broadcasts will cause problems with more than a few thousand hosts.
* One of the reasons we create different networks (zipcodes)
* These networks are connected by routers - our topic for next week!