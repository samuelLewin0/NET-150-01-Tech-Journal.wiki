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

***
* Instead of using a subnet mask you can use CIDR notation (Prefix Mask)
* Prefix Mask (aka CIDR Notation):
  * The address is followed by a number that represents the number The address is followed by a number that represents the number of bits (prefix length), beginning from the left, that apply to the of bits (prefix length), beginning from the left, that apply to the network.
  * A slash (/) is used to separate the address and the prefix length. A slash (/) is used to separate the address and the prefix length.

* Ex. 192.168.10.2/24
  * Means that the first 24 bits are the network portion.
  * The last 8 bits are the host portion.

***
* This tool can help you find these masks
<img width="602" height="436" alt="{9D454F91-E55C-4CC4-98BE-3BB9B0E0E67D}" src="https://github.com/user-attachments/assets/96af78dd-a14a-446b-b01d-8a45827c86b5" />