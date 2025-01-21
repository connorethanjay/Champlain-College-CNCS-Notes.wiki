# Ping
Finding live hosts is typically done using a Ping command, or via TCP/UDP Network Scanning.

Finding open ports on a live host in comparison is done using TCP/UDP Port Scanning.

## ICMP Codes
<img src=https://github.com/user-attachments/assets/b5e40c69-74c1-49d8-9deb-bc183e190422 width=600px>

## Ping Sweeping
Used to scan a network for live hosts, however this is very noisy, and often ICMP requests are blocked.

## NMAP
NMAP is a widely used scanning tool, which can scan for open TCP UDP, ICMP, etc services. The targets, intensity of the scan, and output formatting can all be changed.

The default NMAP scan is a scan with an ICMP echo request, TCP SYN packet to port 443, a TCP ACK packet to port 80, and an ICMP timestamp request. It then performs a 1,000 port scan. This can of course be modified.

### Examples of NMAP options
* -sS - SYN Scan - Default scan option which is used when no scan option is defined. It initiates a TCP connection, but does not complete the three way handshake.
* -sT - TCP Connect Scan - Used to gather more information about the host than a stealth scan, since it is a full TCP connection. Completes the three-way handshake.
* -sU - UDP Scan - Must be run under sudouser permissions, UDP scans expect to receive replies back from systems that have the tested ports closed.
* -sP - Ping Scan
* -sO - Protocol scan
* -sL - DNS scan
* -p - Port selection eg. 1-1023. -p- is a shortcut for 1-65535.
## ARP Ping-Host Discovery
NMAP will send "arp pings" (Reverse ARP Requests?) which can be disabled using --disable-arp-ping. ARP is often blocked on networks.
