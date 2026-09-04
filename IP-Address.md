## What is an IP Address?

***
* 3rd layer of the [[OSI Model]]
* 32-bit number
* Typically displayed as four 8-bit numbers with dots in between
  * called dotted decimal notation
  * Each 8-bit number is called an octet
* Binary IP Address:
  * 10000001101010100001001011011100
* Translated to dotted decimal:
  * 129.170.18.220

***

* IP Address includes both the Network ID (zip code) and Host ID
(street address)
* Net ID is always at the beginning of the address
  * IP address is always 32 bits but…
  * Net ID can be different lengths – anywhere from 8 to 30 bits.
  * Host ID is whatever is left over
  * Subnet Mask – defines how many bits are in the Net ID

***

* Example:
* Binary IP Address:
  * 10000001101010100001001011011100
* Translated to dotted decimal:
  * 129.170.18.220
* Subnet mask is /24
  * Means first 24 bits are Network ID
* So,
* Network ID is 129.170.18
  * Host ID is 220

***

* An organization “owns” 129.170.0.0/16
* This means they can assign any IP address from 129.170.0.1 to 129.170.255.254
* Subnet Masks also written in dotted decimal
  * /16 is also 255.255.0.0
  * /24 is 255.255.255.0
  * Basically – all 1’s for the Network ID