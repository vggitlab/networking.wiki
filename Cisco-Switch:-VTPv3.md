- VTP is a Layer 2 messaging protocol that maintains VLAN configuration consistency by managing the addition, deletion, and renaming of VLANs within a VTP domain. VTP domain is made up of one or more network devices that share the same VTP domain name and that are interconnected with trunks.
- VTP minimizes misconfigurations and configuration inconsistencies that can result in a number of problems, such as duplicate VLAN names, incorrect VLAN-type specifications, and security violations.

### Configuration:

  `vtp version 3`

  `vtp domain SWITCH`
  
  `vtp mode server`

  `vtp password CCNP hidden`

  `do vtp primary`

***

### Verification Commands:
  
  `show vtp status`

  `show vtp password`

  `show vtp interface`

  `show vtp devices`

  `show vtp counters`

***
