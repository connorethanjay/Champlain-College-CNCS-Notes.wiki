# Linux introduction
I daily drive linux on my machines that are Windows from the manufacturer, however I have been without a daily Linux machine for some time. My new machine should be here soon.
## Networking on CentOS
* While logged in as root, open nmtui using the cli, then select edit a connection
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/3d45f73a-432d-45a3-aebe-f8c33e4218e4)
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/21efa117-19a1-44e9-8654-024a54ac9db2)
* Select your NIC/adapter you want to use
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/7fe726de-fd2f-45ea-a84b-650f74d2e053)
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/b716d7c1-bade-44cd-be90-f76e47140556)
* In this case, we will use the address scheme given to us. 
     * Our IP should be 10.0.5.3.
     * Our gateway should be our Pfsense firewall of .5.2
     * Our DNS server should be our AD server of .5.5. 
     * We will also input a search domain of “yourname.local” (in this case, my name) to follow the same format as the other hosts on the network.

## Commands

* cat: Searches through a file (such as a text file) and prints it's content as output in the terminal. Very useful when using SSH to replace an SSL certificate or editing a website. (Essentially converts standard input to output) Supports scrolling as well and can copy files too.
    * tac: displays content in reverse, same methodology as cat.

* head & tail: Each of these print in the terminal the first or last ten lines of a file, example being a text file. It functions like the cat command. You can change the amount of lines you want displayed using the -n# or -# option.

* grep: searches for a line with a specific string (or just specific text) within a file.

## Poorly edited screenshot showing the commands being used
![Screenshot 2024-01-28 at 9 02 33 PM](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/f2cf7b99-1aa4-40ba-8e3a-b7dda817c057)

![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/1a579333-8f10-45cc-b673-04cdd9de54f3)
