## Openstack Introduction

Openstack is an open-source cloud-computing platform similar to VMWare ESXi, Platform 9, and Hyper-V, but is typically deployed on Ubuntu-based (Debian-based) Linux distributions. I will be using Microstack for this lab as Canonical's Openstack deployment guide has recently had some issues which break deployment on Ubuntu 24.04.

## Deploying Microstack on a single node:


* sudo snap install microstack --devmode --beta
  * This will install the microstack snap / package.
* sudo microstack.init --auto --control
  * This will deploy the VM as a Microstack control node, providing the management interface
  * Example during command execution:
  * <img width=60% alt="image" src="https://github.com/user-attachments/assets/04554eed-b3db-4cad-b056-42a6ecb1b949" />
* sudo snap get microstack config.credentials.password
  * This will display the web gui's admin password.

## Reflection

I spent quite a lot of time trying to deploy Openstack via the Openstack snap, rather than Microstack. It was not the right decision since Microstack does not have any critical issues that break the deployment at the time of writing this reflection (11/24/2025). Here is the link to documentation on Microstack which I referenced for the deployment. https://opendev.org/x/microstack

# Deliverables

Deliverable #1: Remote access - DWService is preferred on Commonality Lab infrastructure

<img width=80% alt="image" src="https://github.com/user-attachments/assets/97a20528-670e-4163-b53c-5fab6523a069" />

Deliverable #2 (Unsuccessful as of 11/26/2025): SSH Access to Microstack Instance

<img width=60% alt="image" src="https://github.com/user-attachments/assets/bab39456-70a1-4852-a12e-acc3de489355" />

Deliverable #3: Overview

<img width=60% alt="image" src="https://github.com/user-attachments/assets/c6a44456-c929-4ea6-ab81-d3f616bd6b91" />

Deliverable #4: Creating a "tiny" instance

* Naming the instance
* <img width=60% alt="chrome_4dLq8f8EzP" src="https://github.com/user-attachments/assets/180f23d0-7da2-4c0c-835d-9d88a2d186b8" />
* Allocating instance source (template to use)
* <img width=60% alt="image" src="https://github.com/user-attachments/assets/b50db833-b13e-4a6e-8286-90c295224c2a" />
* Setting allocated compute resources
* <img width=60% alt="image" src="https://github.com/user-attachments/assets/96d7eee5-32a1-4809-91e8-a350f579b901"/>
* Allocating networks
* <img width=60% alt="image" src="https://github.com/user-attachments/assets/4c485ee0-0cc5-41e9-bc59-42e4116acbbb"/>
* Next.. Next.. until we get to Key Pair, create a key pair so we can SSH into the instance:
* <img width=60% alt="image" src="https://github.com/user-attachments/assets/e66ff1cb-63fb-4fe3-8012-a2a6ac61a912"/>
Deliverable #5: Console access

<img width=60% alt="image" src="https://github.com/user-attachments/assets/d5828258-37e2-4c8d-a89b-1e6cbc003768" />

Deliverable #6: I can't get in via SSH (for some reason, none of the instances allow me to SSH in, even with the created key pairs, so I will demo this with the console)

<img width=60% alt="image" src="https://github.com/user-attachments/assets/ae0e1aeb-030a-4b10-8b08-41f804e16226" />

Deliverable #7: Network Topology in Microstack

<img width=60% alt="image" src="https://github.com/user-attachments/assets/3d6e0799-9f54-4ebc-8479-8119166a86eb" />

Deliverable #8: This reflection!