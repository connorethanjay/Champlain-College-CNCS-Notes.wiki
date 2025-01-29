## Disabling the Default Log Format Template
Modify /etc/rsyslog.conf with sudouser access -- Comment out #ActionFileDefaultTemplate (line #35)
* <img src=https://github.com/user-attachments/assets/06098acd-b0bd-4fa6-9846-294eb303d7b5 width=500px>
In the Web01 VM, it is line #34 under a different line, however in the Log01 VM, it is line #35.
* <img src=https://github.com/user-attachments/assets/d0799c83-821e-49f0-a2b6-4a1fd884cffb width=500px>
# Using a template
* Your configuration template must be placed in the /etc/rsyslog.d configuration directory. Below is a working example of a template after restarting the rsyslog service.
* <img src=https://github.com/user-attachments/assets/76c15c32-e9a7-470f-a0eb-d2da56a481ed width=1000px>
* <img src=https://github.com/user-attachments/assets/fd4cb10e-4ca3-4667-8a26-4e44011aaa16 width=1000px>
