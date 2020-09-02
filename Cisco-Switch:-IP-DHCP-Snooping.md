
### Configuration:

Step 1: **Configure DHCP Snooping trusted interfaces. Trusted interfaces have to be "_Trunk_" connections and connections between switch and DHCP server. By default all interfaces are untrusted.**

 `configure terminal`
 
 `interface g0/0`

 `ip dhcp snooping trust`
    
    
Step 2: **Enable DHCP snooping on VLAN.**
  
 `ip dhcp snooping vlan 100`
  
Step 3: **Activate DHCP Snooping on the switch.**
  
 `ip dhcp snooping`
  
Step 4: **Enable IP Snooping on interfaces, which connected to client devices.**
  
 `interface g0/1`

  `ip verify source`
  

***

### Verification commands:
- DHCP Snooping

 `show ip dhcp snooping`

 `show ip dhcp snooping binding`

 `show ip dhcp snooping binding vlan 100`

 `show ip dhcp snooping statistics`


***