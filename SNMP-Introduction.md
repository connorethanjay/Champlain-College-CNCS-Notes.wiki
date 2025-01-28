## Enabling SNMP on PfSense
* SNMP Daemon must be enabled.
  * Community String must be changed.
  * Set the binding interface to the LAN interface for internal hosts.
* <img src=https://github.com/user-attachments/assets/580d147c-c29a-4f0c-bd54-6b3994a4a450 width=500px>

## SNMP Service Security Configuration on Windows AD Server (AD01)
  * Community string is the one we set prior (SYS265).
  * Accepting SNMP traffic from network monitoring VM (NMON01), forwarding to AD01.
* <img src=https://github.com/user-attachments/assets/6963be33-8502-48ed-aff5-74155a42f6b3 width=500px>

***

* Querying AD01 for statistics & uptime via NMON01 with SNMPwalk.
<img src=https://github.com/user-attachments/assets/5f730517-718f-4973-93be-b2230e18e5e7 width=1000px>