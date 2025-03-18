## Pippin Lab Reflection (Short, need to move onto other labs)

* Lock down MySQL / MariaDB Databases
  * The Administrator of the Pippin Server should not have used the same password for both the peregrin.took user as the root user. This allowed me to get root access into the MariaDB database (then getting user hashes which could be cracked)
  * DON'T PUBLICALLY PUBLISH YOUR PASSWORDS IN FTP
    * Not sure why the Administrator did this as this is an incredible security risk, but they did so anyways, potentially for ease of access.