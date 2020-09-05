Port security feature is used to restrict input to an interface by limiting and identifying MAC addresses of the workstations that are allowed to access the port. When you assign secure MAC addresses to a secure port, the port does not forward packets with source addresses outside the group of defined addresses. If you limit the number of secure MAC addresses to one and assign a single secure MAC address, the workstation attached to that port is assured the full bandwidth of the port.


### Configuration:

Step 1: **Configure Port-Security**

 `int range g0/0-2`

   `switchport port-security maximum 10`

   `switchport port-security violation protect`

   `switchport port-security mac-address sticky`

   `switchport port-security`


 `int range g0/4`

   `switchport port-security maximum 10`

   `switchport port-security violation protect`

   `switchport port-security mac-address 0000.0000.0003 (Static secure MAC)`

   `switchport port-security`

Step 2: **Enable error recovery for port security**

 `errdisable recovery cause psecure-violation`

 `errdisable recovery interval 600`

Violation can be:
- protect — when the maximum number of secure MAC addresses has been reached, packets from devices with unknown source addresses are dropped until you 
  remove the necessary number of secure MAC addresses from the table. In this mode, you are not notified when a security violation occurs.
- restrict — port security violation restricts data and causes the SecurityViolation counter to increment and send an SNMP trap notification.
- shutdown — interface is error-disabled when a security violation occurs.


***

### Verification Commands:
 
 `show port-security`

 `show port-security interface g0/0`


***


