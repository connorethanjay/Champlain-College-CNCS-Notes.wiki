## Wazuh
Wazuh is a free and open-source network security platform used to prevent / detect / respond against network threats.
## Installation
* curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh 
  * Downloads the wazuh-install script file from Wazuh's official site. Initially we were supposed to use version either 4.10 or 4.3, however there has been an issue reported with both versions and our Ubuntu Server VMs, so we will be using version 4.7 which installs successfully.
* sudo bash ./wazuh-install.sh -a -i
  * Installing Wazuh via the automated script file.

