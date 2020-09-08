- VTP is a Layer 2 messaging protocol that maintains VLAN configuration consistency by managing the addition, deletion, and renaming of VLANs within a VTP domain. VTP domain is made up of one or more network devices that share the same VTP domain name and that are interconnected with trunks.
- VTP minimizes misconfigurations and configuration inconsistencies that can result in a number of problems, such as duplicate VLAN names, incorrect VLAN-type specifications, and security violations.

### Configuration:
- Version 2 (Version 1 is default)
  
  `vtp domain SWITCH`

  `vtp version 2`

  `vtp mode server`

  `vtp password CCNP`