Step 1: **Enable IP Source Guard on interfaces connected to client devices.**
  
 `interface g0/1`

  `ip verify source`


- IP Snooping

 `show ip source binding`

 `show ip source binding dhcp-snooping`

 `show ip source binding vlan 100`