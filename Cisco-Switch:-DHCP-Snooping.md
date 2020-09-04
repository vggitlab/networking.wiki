DHCP snooping is a security feature that acts like a firewall between untrusted hosts and trusted DHCP servers. The DHCP snooping feature performs the following activities:

• Validates DHCP messages received from untrusted sources and filters out invalid messages.

• Rate-limits DHCP traffic from trusted and untrusted sources.

• Builds and maintains the DHCP snooping binding database, which contains information about untrusted hosts with leased IP addresses.

• Utilizes the DHCP snooping binding database to validate subsequent requests from untrusted hosts.

Other security features, such as IP Source Guard, dynamic ARP inspection (DAI), also use information stored in the DHCP snooping binding database.

DHCP snooping is enabled on a per-VLAN basis. By default, the feature is inactive on all VLANs. You can enable the feature on a single VLAN or a range of VLANs.

### Configuration:

Step 1: **Configure DHCP Snooping trusted interfaces. Trusted interfaces have to be "_Trunk_" connections and connections between switch and DHCP server. By default all interfaces are untrusted.**

 `configure terminal`
 
 `interface g0/0`

 `ip dhcp snooping trust`
    
    
Step 2: **Enable DHCP snooping on VLAN.**
  
 `ip dhcp snooping vlan 100`
  
Step 3: **Activate DHCP Snooping on the switch.**
  
 `ip dhcp snooping`
  

***

### Verification commands:

 `show ip dhcp snooping`

 `show ip dhcp snooping binding`

 `show ip dhcp snooping binding vlan 100`

 `show ip dhcp snooping statistics`


***