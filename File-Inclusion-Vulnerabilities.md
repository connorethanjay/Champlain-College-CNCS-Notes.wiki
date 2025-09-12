# File Inclusion Vulnerabilities

Path Traversal syntax:

* /../ = A single folder or directory.
* Example: /../../../etc/passwd

If "allow_url_include" is turned on in the PHP.ini config file, you can perform a remote file inclusion. A local example would be running a python web server with a PHP script intended to damage a PHP web server.

* <img alt="Screenshot 2025-09-12 at 10 20 58 AM" src="https://github.com/user-attachments/assets/763b608a-9186-4e2d-a497-319a9c8b0502" />
* <img alt="Screenshot 2025-09-12 at 10 29 59 AM" src="https://github.com/user-attachments/assets/5d4766a2-7434-448d-9bad-1adb3b41dcd1" />
