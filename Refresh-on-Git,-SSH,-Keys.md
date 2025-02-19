## Creating a key pair with SSH-Keygen

* ssh-keygen -t (type) -C (comment)
  * ssh-keygen -t RSA -C "SYS265"
* You will be prompted for where to save the key, which defaults to the user's /home directory/.ssh/id_rsa.
* Enter a passphrase if desired, you will enter it twice to double check.

## Using a key pair to log in a user

* To log a user in using a key pair, the private key must be on the host, while the public key must be in the user's home directory, specifically in the path /.ssh/authorized_keys.

<img src=https://github.com/user-attachments/assets/8423ad12-157e-478c-aa64-6d0138b48adc width=65%>

## Git

* Git clone - Downloads the Github repository to your files.
* Git pull - If you have access to the repository, it will pull the latest changes
---
* Git add . - Stages all new files to the queue for the repository
* Git commit - Essentially making a savepoint prior to making a new change to the repository.
* Git push - Making a new change to the repository by pushing the latest changes to the repository.
