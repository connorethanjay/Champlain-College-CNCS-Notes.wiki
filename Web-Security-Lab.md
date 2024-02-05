# Web Security Lab
Hosting DVWA (Damn Vulnerable Web Application) on a VM for testing + Learning how to do SQL Injections in more depth.
## SQL Injections
* Placement of malicious code in an SQL query that may allow a hacker to access data via a website vulnerability.
* Example:
* ' and 1=0 union select null, concat(first_name,0x0a,last_name,0x0a,user,0x0a,password) from users #
* ![Screenshot 2024-02-04 at 8 48 41 PM](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/64e51d75-5348-4867-bf82-00c99bc31b1f)
* Outputs a firstname, a last name, a username, and a hashed password for each user, Oooh, shiny!
* Example of a password cracker, though this is a very rudimentary example as these are simple passwords found in the wordlist. A strong auto-generated password would not be easily cracked like this.
* ![Screenshot 2024-02-04 at 8 52 08 PM](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/bcfb2632-2b5c-4d76-9d08-ef7ef77ee249)
