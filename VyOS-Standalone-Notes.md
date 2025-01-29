# VyOS
VyOS is an open source Debian-based router / firewall operating system and is configured very similar, though of course with it's differences to a Cisco router. So far, it seems entirely based on a command line interface.

Examples of equivalent commands:

* configure (VyOS) = configure terminal (Cisco)
* commit + save (VyOS) = copy running-config startup-config (Cisco)
* show interfaces (VyOS) = show ip interfaces brief (Cisco) or show ip interfaces (Cisco, more detailed information)
* set system login user [username] authentication plaintext-password [password] (VyOS) = Varying methods in Cisco. Eg. password [password] in VTY or Console line.
* set system host-name _**hostname**_ (VyOS) = hostname _**hostname**_ (Cisco)
* set interfaces ethernet eth0 description "XYZ" (VyOS) = (config-if)# description "XYZ" (Cisco)
* set interfaces ethernet ethX address IPADDRESS/MASK (VyOS) = (config-if)# ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 (VyOS) = ip route 0.0.0.0 0.0.0.0 10.0.17.2
  * (Creating a default static route towards 10.0.17.0 which is the next hop.)
* set system-name-server 10.0.17.2 = ip name-server 10.0.17.2

***

### Configuring outbound NAT for the DMZ interface. 
* #1. set nat source rule 10 description "NAT FROM DMZ to WAN" (Adding a description)
* #2. set nat source rule 10 outbound-interface eth0 (Setting the WAN interface as the outbound interface for NAT)
* #3. set nat source rule 10 source address 172.16.50.0/29 (Setting the DMZ subnet as the source for NAT)
* #4. set nat source rule 10 translation address masquerade (Setting NAT Masquerade, allowing your DMZ network to hide behind the WAN network)
### Configuring DNS request forwarding from DMZ
* #1. set service dns forwarding listen-address 172.16.50.2 (50.2 is the DMZ Interface address)
* #2. set service dns forwarding allow-from 172.16.50.0/29 (Allowing forwarding from the DMZ subnet)
* #3. set service dns forwarding system (Allows DNS forwarding)

### Forwarding log messages to a remote syslog server

* #1. set system syslog host xxx.xxx.xxx.xxx **_(remote syslog server IP)_** facility XXXX **_(The type of log message, eg. failed logins)_** level XXXX **_(Severity Level)_**
* #2. commit
* #3. save
