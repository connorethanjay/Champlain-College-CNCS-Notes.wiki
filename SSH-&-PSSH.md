# SSH & PSSH
SSH is a program for logging into a remote machine and for executing commands on a remote machine.  It is intended to provide secure encrypted communications between two untrusted hosts over an insecure network. 

PSSH is an application for executing SSH & commands through SSH on multiple hosts at once. This can be useful for automation purposes.
# Syntax
SSH by default uses port 22, however the -p option can be used to specify ports.

The -l option specifies a login name, but this can also be mitigated by typing in your login name like: loginname@hostname

Example config:
SSH -l connor.admin 192.168.1.1 -p 2222

