# VyOS
VyOS is Debian-based and is configured very similar, though of course with it's differences to a Cisco router. So far, it seems entirely based on a command line interface.

Example of equivalent commands:

* configure (VyOS) = configure terminal (Cisco)
* show interfaces (VyOS) = show ip interfaces brief (Cisco) or show ip interfaces (Cisco, more detailed information)
* set system host-name _**hostname**_ (VyOS) = hostname _**hostname**_ (Cisco)
* commit + save (VyOS) = copy running-config startup-config (Cisco)
* set interfaces ethernet eth0 description "XYZ" (VyOS) = (config-if)# description "XYZ" (Cisco)
* set interfaces ethernet ethX address IPADDRESS/MASK (VyOS) = (config-if)# ip address xxx.xxx.xxx.xxx xxx.xxx.xxx.xxx
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2 (VyOS) = ip route 0.0.0.0 0.0.0.0 10.0.17.2
  * (Creating a default static route towards 10.0.17.0 which is the next hop.)
* set system-name-server 10.0.17.2 = ip name-server 10.0.17.2