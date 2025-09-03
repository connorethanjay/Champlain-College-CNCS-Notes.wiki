## Milestone One Lab Reflection

In this lab (week two of the class), I accessed the Supermicro assigned to me via the virtual console (using HTML rather than the Java Web Start console). This is something very familiar to me as I used to do this very often when setting up the Commonality Lab during my junior year. I have since purchased a physical rackmount console to use with my servers.

Prior to installing VMWare ESXi onto the host, I attempted to load the ISO as virtual media, but this was unsuccessful. No problem as USBs work just fine. I installed ESXi onto the smaller drive in order to use the largest drive for storing our VMs and VM installation media.

I assigned a static IP matching my host IP address in the table (.3.208) and a hostname of super8.

I then created a datastore using the larger of the two drives, added a folder for ISOs, and uploaded ISOs.

Then, I created a vSwitch and new port group for our internal VMs.

***

I installed PfSense and set the IP addressing information based on the assigned information in the table. I also performed a minimal installation of Xubuntu on the MGMT-01 VM, then took a snapshot after powering off the VM and removing the ISO file. Afterwards, I finished up the setup for pfsense via the web interface.

Milestone #1 Deliverable #1 (Logged into ESXi host)
<img alt="{62AF9741-1CA2-416F-A950-50FC995DB0C1}" src="https://github.com/user-attachments/assets/106e549f-92dd-45eb-8cbe-53c3de8e0fc6" />

Milestone #1 Deliverable #2 (Created a second datastore with ISOs folder, uploaded specified ISO files)

<img alt="{ECF363C9-AE6C-4FC6-A140-548972FCA86B}" src="https://github.com/user-attachments/assets/9e03f46d-2577-4eae-a20f-c20af90f1517" />

Milestone #1 Deliverable #3 (Created a new vSwitch and port group)

<img alt="{72C4B3BE-9039-4095-B595-D82144B5FE04}" src="https://github.com/user-attachments/assets/ee17be48-c834-42f7-93b7-df7754e6273b" />

Milestone #1 Deliverable #4 (Proof of connectivity)

<img width="687" height="392" alt="{D3E4BA8B-9612-4D8B-A363-41600ACCC64C}" src="https://github.com/user-attachments/assets/fd0fd70f-8a68-46ac-8069-b332ce442b63" />

