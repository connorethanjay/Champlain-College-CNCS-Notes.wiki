## Openstack Introduction

Openstack is an open-source cloud-computing platform similar to VMWare ESXi, Platform 9, and Hyper-V, but is typically deployed on Ubuntu-based (Debian-based) Linux distributions. I will be using Microstack for this lab as Canonical's Openstack deployment guide has recently had some issues which break deployment on Ubuntu 24.04.

## Deploying Microstack on a single node:


* sudo snap install microstack --devmode --beta
  * This will install the microstack snap / package.
* sudo microstack.init --auto --control
  * This will deploy the VM as a Microstack control node, providing the management interface
  * Example during command execution:
  * <img width=60% alt="image" src="https://github.com/user-attachments/assets/04554eed-b3db-4cad-b056-42a6ecb1b949" />


