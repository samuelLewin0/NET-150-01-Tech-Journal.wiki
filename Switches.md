## What is a switch?

***
* Switches are Layer 2 devices - and inspect packets for MAC addresses
* Keep track of which MAC addresses are connected to which physical ports

***
### What are Switch Lookup Tables?

***
Switches store MAC address and Port information in a table
* Different Names for table
  * CAM Table
  * MAC Table
  * Lookup table
* In diagram:
  * C sending to A
  * Switch knows to just send to Port 2
<img width="691" height="335" alt="{3D1223FB-F33F-4279-9CFE-9780BFA1F95B}" src="https://github.com/user-attachments/assets/df9053c2-a437-4483-acb9-c4f74b4b8747" />

***
When switch is first turned on, it acts like a hub until table is built...
* When switches don’t know a MAC:
* Will “flood” out all ports (like a hub)

<img width="633" height="567" alt="{810E09CB-539A-452E-AE65-BEF23320F8F8}" src="https://github.com/user-attachments/assets/a812e53f-a92d-4ac0-ae92-5b7975e4b369" />

***
<img width="740" height="565" alt="{0AF5A06D-4622-4569-BE40-7EAE5AFEA4B2}" src="https://github.com/user-attachments/assets/0a99a2e2-4651-4402-b332-62a6185517d5" />
