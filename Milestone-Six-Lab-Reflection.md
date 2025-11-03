3:06 AM - This will all be done via nested virtualization under a Windows Server 2025 VM (hosted on my ESXi cluster). Apologies for the delay in submitting this lab as I have been incredibly busy with just about everything. Work, classes, capstone. I am not sure how much more I can do before I crumble.

I installed HyperV and the RSAT Management Tools via the Server Manager's Add Roles and Features tab, as usual. This is typical for a Windows Server Role.
Windows Admin Center is installed by running an executable. The majority of the options you can leave as default, but change your certificate to self-signed since you do not already have a certificate on the machine. The self-signed certificate will not last more than 60 days but it will work for now.

Configuring the network adapters in Hyper-V was pretty straight forward, very similar to an ESXi host. I skipped the initial configuration wizard, then added an external V-Switch (assigned to the virtual ethernet on my VM) for the WAN, and an internal V-Switch not assigned to any interfaces for the LAN network.

Installing OPNSense is the same as before.


Deliverable #1 - Server Manager (Local Server) page, displaying general information.

<img width=60% alt="image" src="https://github.com/user-attachments/assets/c1b7add7-c045-4209-bd19-b540a664920a" />

Deliverable #2 - Windows Admin Center (The side-panel looks an awful lot like the Microsoft Azure Admin Portal!)

<img width=60% alt="image" src="https://github.com/user-attachments/assets/59fe34db-0ac8-4b7a-a27c-7c715a945819" />
