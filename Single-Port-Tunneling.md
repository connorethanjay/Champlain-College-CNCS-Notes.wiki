## Single Port Tunneling Activity

In this scenario, we SSH into the VM (VM is behind a firewall), then create a directory for our web server's HTML files.

<img width="1406" height="579" alt="image" src="https://github.com/user-attachments/assets/9ec44f04-53ec-4637-b245-8692abb90e31" />

Since the VM is behind a firewall, the specifed port will not be accessible without tunneling or some other method. Method #1 is if we have direct SSH access.

<img width="1871" height="128" alt="image" src="https://github.com/user-attachments/assets/d4fb245c-b09d-43bd-bb5f-75839222798b" />

Using SSH tunneling (I believe that is the term), we can connect to that remote web server (behind the firewall) via the standard 127.0.0.1 loopback address.

<img width="1881" height="149" alt="image" src="https://github.com/user-attachments/assets/8fd7fbfe-eb23-4a9b-9065-a522cd49fb98" />

<img width="1165" height="185" alt="image" src="https://github.com/user-attachments/assets/c14e7c6c-39dd-4cb5-8c98-a3d312cdcdc4" />

<img width="1581" height="278" alt="image" src="https://github.com/user-attachments/assets/fa9fdcce-8880-45fa-b873-c07199a2e990" />


***

