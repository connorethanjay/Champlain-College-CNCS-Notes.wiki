## Wazuh
Wazuh is a free and open-source network security platform used to prevent / detect / respond against network threats.
## Installation
* curl -sO https://packages.wazuh.com/4.7/wazuh-passwords-tool.sh 
  * Downloads the wazuh password utility from Wazuh's official site. This is to change passwords for the Wazuh dashboard after setup, eg. the Dashboard Admin password.
* curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh 
  * Downloads the wazuh-install script file from Wazuh's official site. Initially we were supposed to use version either 4.10 or 4.3, however there has been an issue reported with both versions and our Ubuntu Server VMs, so we will be using version 4.7 which installs successfully.
* sudo bash ./wazuh-install.sh -a -i
  * Installing Wazuh via the automated script file.
## Wazuh Dashboard
<img src=https://github.com/user-attachments/assets/a878d7c2-baee-45ba-9ee7-8eae64b476e0 width=65%>


## Deploying a RHEL-based Agent
* In our specific use case, we select the amd64-RPM package option for our host Web01 (Since it is an x86-64 Rocky Linux host).
* We also need to enter the IP address / Hostname (depending on your environment) of our server, and preferably the hostname of our client. We will also select the Linux group that I created earlier (Created by navigating to Management > Groups)
* Copy the agent installation command that Wazuh generates for the host. This installation is tailored for the particular host you are adding. Do not reuse it for other hosts.
* Once completely installed, you will need to start and enable the Wazuh-agent service.

## Viewing security events

Agents > _Your host of choice_ > Security Events

In this example, I am viewing a failed login with a nonexistent user account.

<img src=https://github.com/user-attachments/assets/9f72bdb2-9e9a-4eb3-a873-43ecd30d1211 width=65%>
