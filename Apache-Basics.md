# Apache Basics & Linux AD Join

* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/0f4e3b34-dac8-4d64-aea8-49656c0a78e7)
* Displays nslookup of web01 (A record & PTR record) & solid ping to champlain.edu
* Install apache (yum install httpd) or alternatively nginx (sudo yum install epel-release nginx)
# Allow ports through firewall
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/189070b9-5fac-49da-b19b-e74e198745b9)
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/75e9bef0-338c-40f0-9b92-ca08c21c8513)
* Allowing the ports (HTTP, HTTPS)
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/edbf0d7b-fc60-4d2d-ae60-e1a79673cda7)
* Starting the apache service
# Realm / Linux AD Join
Install the following:
* sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
* Input domain administrator credentials & domain name
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/f1ab5072-8162-42c4-9840-de7a1b9d2b40)
* List domain properties with "realm list"
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/a7c7ebb5-f924-4d69-b5ff-071b3d0998b0)


