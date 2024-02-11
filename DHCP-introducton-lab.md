# DHCP Introduction Lab
## Notes going in
* Our DHCP machine is running CentOS, and according to our lab guidelines, we are asked to use the yum package manager. I am fortunately in the process of learning yum. I do however recall using DNF last time I used CentOS as my previous instructor had used it.
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/42d28404-704c-4b27-bb14-697817bedd37)
* Essentially the concept / syntax is the same as DNF, but different than other package managers such as APT or pacman.
## Vim Notes
* New to Vi, that's for sure. Similar to nano, slightly different to use.
* Command mode for file manipulation, insert mode for text writing (very reduced explanation)
* The screenshot below displays the insert mode signal. It will not say insert when you are in command mode.
* :w to write changes, :wq to write changes and quit.
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/ae14b8ab-a983-4dc1-af57-f42d57ec1820)
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/a1c3e1f5-1071-452b-a8fe-532b37ebed02)
* Note: I specified lease time as per lab instructions of 1 hour default / 4 hours maximum.
## Firewalld
* Firewall daemon | firewall-cmd is the command line client for firewalld and provides a method to manage the configurations.
* firewall-cmd --list-all (run as sudouser) shows the default firewall rules.
#### Commands we need to know for firewall-cmd
* firewall-cmd
    * --list-all
    * --reload
    * --add-service=(blank)
    * --add-service=(blank) --permanent
## Brief DHCP Packet Analysis