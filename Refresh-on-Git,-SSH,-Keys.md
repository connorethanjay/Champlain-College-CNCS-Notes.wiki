## Creating a key pair with SSH-Keygen

* ssh-keygen -t (type) -C (comment)
  * ssh-keygen -t RSA -C "SYS265"
* You will be prompted for where to save the key, which defaults to the user's /home directory/.ssh/id_rsa.
* Enter a passphrase if desired, you will enter it twice to double check.

## Using a key pair to log in a user

* To log a user in using a key pair, the private key must be on the host, while the public key must be in the user's home directory, specifically in the path /.ssh/authorized_keys.

<img src=https://github.com/user-attachments/assets/8423ad12-157e-478c-aa64-6d0138b48adc width=65%>

