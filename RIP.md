## What is RIP?

***
* RIP stands for Routing Information Protocol
* It is one of the oldest distance-vector routing protocols, which uses the hop count as a routing metric

***
* RIP avoids routing loops by employing a limit on the number of hops permitted in a path from the source to a destination
* The maximum number of hops permitted for RIP is 15
  * A hop count of 16 is considered an infinite distance, in other words the route is considered unreachable
  * Despite this limitation, RIP works great for basic route communications between devices

***
* Cisco routers don't enable RIPv2 by default. To use RIPv2, you must use the ver 2 command in RIP Router Configuration Mode

* Configuring RIP involves 
  * Enabling it on the router
  * and, declaring which of the directly connected networks should be advertised

* Here is the configuration for R2 in our example:
  * From "config" mode type:
    * "router rip"
  * This will now put you in "router config mode"
  * Then specify the version with
    * "version 2"
  * And then specify the networks directly connected to the Router, i.e.:
    * "network 192.168.30.0"
    * "network 10.10.20.0"