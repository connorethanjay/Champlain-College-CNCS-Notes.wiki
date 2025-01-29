# Rsyslog Notes

To install Rsyslog (if it is not already installed), you would use your package manager. Eg. yum install rsyslog OR dnf install rsyslog (Must have sudouser access).

To enable reception of either UDP or TCP syslog messages, you must uncomment (Removing the # symbols) of the rsyslog server. An example below is a syslog server with both UDP and TCP enabled.

![image](https://github.com/user-attachments/assets/64f228ec-f68e-4d0b-87ae-fe42c8cb3828)

To check if rsyslog is listening, use Netstat, optionally with the -tupan options (-t & -u displays TCP and UDP connections, -p shows protocol statistics, -a displays active connections and open sockets, and -n always show IP addresses), and grep for port 514 (rsyslog's port)
![chrome_r5aAGXTO6W](https://github.com/user-attachments/assets/021f8fd4-ee4d-4d7b-8cf6-ef14b7bc533b)

To configure an rsyslog client (the client must have rsyslog installed), create a .conf file in /etc/rsyslog.d/ and write user.notice @xxx.xxx.xxx.xxx (Where xxx.xxx.xxx.xxx is your rsyslog server). Note that @ is for UDP, and @@ is for TCP. The term "user" determines the syslog facility and notice determines the priority of the message.

You can use the logger command to send a message. Example being logger -t (the -t flag tags the message with the next string you write, eg. test) = logger -t test "XYZ"
## Logging authorization

Within the remote-syslog client config file, adding authpriv.* @xxx.xxx.xxx.xxx (the specified remote-syslog server IP) will send all logs relating to logins (failed logins for example) to the remote syslog server.

*<img src=https://github.com/user-attachments/assets/09ef786c-78b0-4fa5-97a3-e1d5fd85dcfe width=500px>