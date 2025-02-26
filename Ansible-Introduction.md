# Ansible Introduction

Ansible is an open-source software suite for automating IT systems and the deployment of applications.

Ansible configuration is done in the YML file format.

Example of an Ansible inventory.txt file:

<img src=https://github.com/user-attachments/assets/4d210e14-3c2a-4c45-8df1-477640206d29 width=20%>

Operations can be done by categorization, eg ansible mailserver -m ping -i inventory.txt.

* This would ping hosts in the mailserver category.