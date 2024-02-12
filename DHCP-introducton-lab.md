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
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/27991bbd-f58c-4b4b-9b49-1726f058d62a)
* Spent like thirty minutes trying to get DHCPD to recognize the new lease time. Note: I specified lease time as per lab instructions of 1 hour default / 4 hours maximum.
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
* ![Screenshot from 2024-02-12 13-53-37](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/8ab41462-9535-4466-9d49-38997121ec48)
   * All packets highlighted
* ![Screenshot from 2024-02-12 13-54-02](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/ea182b09-3adf-4783-b81e-993eb39e3e14)
   * Discover packet, note that this packet's data focuses on the host rather than the server.
* ![Screenshot from 2024-02-12 13-54-20](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/3920aef3-ade3-43ba-83ab-5340b099f587)
   * Offer packet, new lease time & has various specified options in DHCPD's configuration.
* ![Screenshot from 2024-02-12 13-54-37](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/b8e27586-aabe-4204-ad30-a4df82259cf0)
   * Request packet, DNS info has been appended & FQDN as well.
* ![Screenshot from 2024-02-12 13-54-44](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/f490f370-2d63-471f-a3f2-83367535fd5d)
   * Acknowledgement packet, info has been "confirmed".
