## Determining Service versions with NMAP
To determine the version of a service running with NMAP, use the -sV flag. This will display the version of any services NMAP finds on the host or hosts you are scanning.

<img src=https://github.com/user-attachments/assets/171e6847-2d9e-4c21-8f75-17eb2c539ca9 width=60%>

## Remote Code Execution on Cupcake Web Server
Using the curl command with the /cgi-bin/status directory, which is the only directory of cgi-bin we have access to, we can execute commands on the web server via the echo command.

* Viewing kernel information via uname.

<img src=https://github.com/user-attachments/assets/70d552b5-d2b2-4229-934a-480c202ab1fb width=60%>

* Viewing /etc/passwd

<img src=https://github.com/user-attachments/assets/fa41845f-b4ef-48bf-b650-c22e3316104d width=60%>

## Finding our target user's password

Our target user account is the samwise user account (not visible in screenshot above). Using the Kali Linux wordlists tool, we can search for likely passwords with the string "samwise". Once we get our results, we can use those in a password-cracking tool called Hydra to break into the samwise user account.

<img src=https://github.com/user-attachments/assets/3c37c2f5-2e8a-4c6c-bb25-0feaabdbc98b width=40%>

<img src=https://github.com/user-attachments/assets/c7604e37-47e8-4e19-9783-d9b31f5c0adc width=60%>

## Transferring the exploit file via python

In our lab, we essentially spin up a quick HTTP server via Python.

> python3 -m http_server [port-number], eg 80 / 8080

Then wget the file via the ip address and path of our Kali Linux VM. eg http://10.0.17.41:8000/filename

<img src=https://github.com/user-attachments/assets/b383a5e1-1990-41d5-88e0-447ffa8f93a1 width=60%>

## Compiling a C executable

In the lab, we needed to link libraries that were not initially linked. 

Without linking, the compiling will of course fail. 

<img src=https://github.com/user-attachments/assets/4de1815c-4950-4434-9ef0-c968dc7db19c width=60%>

When you link the libraries, the compiling will succeed.

<img src=https://github.com/user-attachments/assets/a4369387-f48f-419a-ab20-562cf7c0d823 width=60%>

