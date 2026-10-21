## What is a Subnet?

***
* Organizations are “assigned” a network address to use on the Internet
  * aka their zipcode
* For example, Champlain College:
  * 216.93.144.0/20 (or 255.255.240.0)
  * This means that all Champlain IP’s have to start with the same 20 bits

***
<img width="737" height="135" alt="{40344D01-BD1D-4A2F-BC75-12A41452A8A6}" src="https://github.com/user-attachments/assets/50424c53-9993-4399-adfd-b5c9b6a61a8f" />
* Green is NetID, Red is Host ID
* All of our system’s IP addresses have to use the same first 20 bits
* For Hosts – we can use the remaining 12 however we want!

***
* However, most organizations need more than one “network”
* As we have learnt, there are limits to how many hosts can be on a network because too many will cause broadcast issues.
* Therefore, organizations can use some of their host bits to create new networks
* Remember: Champlain can’t change first 20,
  * but changing mask to /24 can take some more bits from the host to make more networks

<img width="736" height="159" alt="{2179E031-DBBC-4B00-86E3-71FE50242B83}" src="https://github.com/user-attachments/assets/0f913fef-f1be-489b-a1eb-6e5e1eba8895" />
* Green: Original Net ID
* Orange: New bits for Net ID
* Red: Host ID

***
* With /24 (or 255.255.255.0) as the mask, each of these are now different networks
  * 216.93.144.0/24
  * 216.93.145.0/24
  * 216.93.146.0/24
  * …
  * 216.93.159.0/24

***
* All 0’s in the Host ID refers to the Network itself – cannot be assigned to a host
* All 1’s in the Host ID is the broadcast – cannot be assigned to a host
### How many Host IPs can be assigned:
<img width="820" height="414" alt="{6E099497-64CA-4C3A-B6CB-18F940615360}" src="https://github.com/user-attachments/assets/bcc1798c-46f9-4128-8bf2-5b415a9cf468" />

***
* Initially, IP addresses were split up into ranges called “classes”.
* Class A = 1.0.0.0 – 127.255.255.255 (SNM = /8)
  * Typically for ISPs and large corporations
* Class B = 128.0.0.0 – 191.255.255.255 (SNM = /16)
  * Typically for universities and medium-sized businesses
* Class C = 192.0.0.0 – 223.255.255.255 (SNM = /24)
  * Typically for small businesses and home networks
* Class D and E do exist but are not applicable here.
  * Multicasting (i.e. streaming and stock market data) and research

***
* Private Ranges not routable on Internet
  * A = 10.0.0.0/8
  * B = 172.16.0.0/12
  * C = 192.168.0.0/24
* Reserved Ranges
  * A = 127.0.0.0/8 Loopback
  * B = 169.254.0.0/16 Link-Local Host Only

***
### Subnetting Example
<img width="732" height="491" alt="{BAC9BB61-3013-465D-A352-D7FD7F878307}" src="https://github.com/user-attachments/assets/93d3e9f2-32ec-4b18-9403-eb75b4e07785" />
* Four Networks:
  * Central Campus: 1,000 Hosts
  * West Campus: 500 Hosts
  * East Campus: 500 Hosts
  * Wireless Network: 1,600 Hosts
<img width="692" height="219" alt="{151666FE-68FB-466F-98F7-B1299F0AE8A7}" src="https://github.com/user-attachments/assets/0260b0be-1d53-41c7-86e3-b88bea173b19" />
* So, Four Networks:
  * Central Campus: 1,000 Hosts can use /22 (or 255.255.252.0)
  * West Campus: 500 Hosts can use /23 (or 255.255.254.0)
  * East Campus: 500 Hosts can use /23 (or 255.255.254.0)
  * Wireless Network: 1,600 Hosts can use /21 (or 255.255.248.0)
<img width="998" height="513" alt="{4A3E2E2C-D791-49D2-8930-E31CFA2F980A}" src="https://github.com/user-attachments/assets/fc46fa39-3b37-4de9-bf5f-b59de670aab0" />
<img width="685" height="529" alt="{04E1EFC1-39A7-4D7F-A6D3-AD5055F3CE45}" src="https://github.com/user-attachments/assets/389d8257-490a-40da-89bc-d02a4616df97" />
<img width="926" height="551" alt="{673383CD-D015-419D-AE72-B299E4FC2A0B}" src="https://github.com/user-attachments/assets/34179661-1347-4f13-8eec-8850b3b5df50" />

