## Openstack Introduction

Openstack is an open-source cloud-computing platform similar to VMWare ESXi, Platform 9, and Hyper-V, but is typically deployed on Ubuntu-based (Debian-based) Linux distributions. I will be using Microstack for this lab as Canonical's Openstack deployment guide has recently had some issues which break deployment on Ubuntu 24.04.

## Deploying Microstack on a single node:


* sudo snap install microstack --devmode --beta
  * This will install the microstack snap / package.
* sudo microstack.init --auto --control
  * This will deploy the VM as a Microstack control node, providing the management interface
  * Example during command execution:
  * <img width=60% alt="image" src="https://github.com/user-attachments/assets/04554eed-b3db-4cad-b056-42a6ecb1b949" />

## Reflection

I spent quite a lot of time trying to deploy Openstack via the Openstack snap, rather than Microstack. It was not the right decision since Microstack does not have any critical issues that break the deployment at the time of writing this reflection (11/24/2025). Here is the link to documentation on Microstack which I referenced for the deployment. https://opendev.org/x/microstack

# Deliverables

Deliverable #1: Remote access - DWService is preferred on Commonality Lab infrastructure

<img width=80% alt="image" src="https://github.com/user-attachments/assets/97a20528-670e-4163-b53c-5fab6523a069" />
