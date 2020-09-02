- IP Source Guard permits IP traffic on an interface to only those sources that have an IP-MAC address
binding table entry or static IP-MAC source entry.
- IP Source Guard is dependent upon DHCP snooping to build and maintain the IP-MAC address binding
table or upon manual maintenance of static IP source entries.
- IP Source Guard can be enabled on Layer 2 interfaces that are not trusted by DHCP snooping.
- IP Source Guard supports interfaces that are configured to operate in access mode and trunk mode.

### Configuration:

Step 1a: **Enable IP Source Guard on interfaces connected to client devices.**

 `configure terminal`
  
 `interface g0/1`

  `ip verify source`

Step 1b: **Enable IP and MAC Source Guard on interfaces connected to client devices. Adding the port-security keyword enables the inspection of MAC addresses.**

 `configure terminal`
  
 `interface g0/2`

  `switchport port-security`

  `ip verify source port-security`


Step 2: **Configure Static IP-MAC bindig**

  `ip source binding 192.168.1.11 001f.28bd.0013 vlan 100 interface g0/2`

Step 3: **Enable DHCP snooping globaly and per VLAN, even if you are using static IP-MAC binding.**

  `ip dhcp snooping`

  `ip dhcp snooping vlan 100`

***

### Verification commands:

 `show ip source binding`

 `show ip source binding dhcp-snooping`

 `show ip source binding vlan 100`


***
