## pfSense Firewall (fw01) 
WAN Interface
* Interface em0, IP Address 10.0.17.110 
* The WAN address of fw01 (.17.110) goes upstream to .17.2.
  * Address conflicts will occur (as usual) if someone uses the same WAN address as me by mistake.
LAN Interface
* Interface em1, IP Address 10.0.5.2
  * The LAN address of fw01 is the default gateway for wks01, mgmt01, ad01, and web01. 

## Server Core Configuration (ad01)
Upon signing in, enter the sconfig (Server Configuration) command to configure basic server settings eg. Network and DNS settings, Hostname, adding another Local Administrator account, or turning on / off telemetry.
<img src=https://github.com/user-attachments/assets/1d0108e8-d27a-488e-8f73-4f7f7f79b570 width=500px>
Installing Active Directory Domain Services & Remote Server Administration Tools onto the VM.
<img src=https://github.com/user-attachments/assets/d50faf5f-36c9-4b66-b895-02c90e8b1d55 width=1000px>
