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

Reverse Tunnel Deliverables

Deliverable #2: ncat session catch

<img width="863" height="241" alt="image" src="https://github.com/user-attachments/assets/d66a5ab5-6b5d-464b-8d4f-eb42ce72bc85" />

Deliverable #3 - SSH reverse tunnel & web access

<img width="1914" height="665" alt="image" src="https://github.com/user-attachments/assets/2f9b3c73-efc5-4faf-ae2c-65c26179e99a" />

<img width="1497" height="754" alt="image" src="https://github.com/user-attachments/assets/dd385aeb-3e2a-4c7a-8d67-75eeaa56795c" />

<img width="1662" height="780" alt="image" src="https://github.com/user-attachments/assets/1cbf5f05-9b10-422c-bdae-3ad6d3d095c5" />
