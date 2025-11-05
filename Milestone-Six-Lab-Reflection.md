3:06 AM - This will all be done via nested virtualization under a Windows Server 2025 VM (hosted on my ESXi cluster). Apologies for the delay in submitting this lab as I have been incredibly busy with just about everything. Work, classes, capstone.

I installed HyperV and the RSAT Management Tools via the Server Manager's Add Roles and Features tab, as usual. This is typical for a Windows Server Role.

Windows Admin Center is installed by running an executable. The majority of the options you can leave as default, but change your certificate to self-signed since you do not already have a certificate on the machine. The self-signed certificate will not last more than 60 days but it will work for now.

Configuring the network adapters in Hyper-V was pretty straight forward, very similar to an ESXi host. I skipped the initial configuration wizard, then added an external V-Switch (assigned to the virtual ethernet on my VM) for the WAN, and an internal V-Switch not assigned to any interfaces for the LAN network. I did have to adjust the port-group I decided to use (CNCS-STU-Sandbox) on ESXi-02 in order to accommodate the SYS350 environment I am building. The settings adjusted were the following:

* Promiscuous Mode = Accept
* MAC address changes = Accept
* Forged transmits = Accept

Installing OPNSense is the same as before. However, I decided to wipe that clean and use VyOS instead so I could get a bit of a refresher. I configured VyOS to serve DHCP, DNS Forwarding, and also use NAT Masquerading.


Deliverable #1 - Server Manager (Local Server) page, displaying general information.

<img width=60% alt="image" src="https://github.com/user-attachments/assets/c1b7add7-c045-4209-bd19-b540a664920a" />

Deliverable #2 - Windows Admin Center (The side-panel looks an awful lot like the Microsoft Azure Admin Portal!)

<img width=60% alt="image" src="https://github.com/user-attachments/assets/59fe34db-0ac8-4b7a-a27c-7c715a945819" />

Deliverable #3 - Internet access from nested Windows VM > VyOS > ESXi Port Group > Access Layer Switches > Dist > Core > Routers > Edge Firewall > Internet

<img width="665" height="550" alt="image" src="https://github.com/user-attachments/assets/77fb9a7d-7e63-4037-9fed-3f010f377f18" />
