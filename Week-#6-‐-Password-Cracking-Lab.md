Our class was able to get into 10.0.5.21 (bios.shire)'s peregrin.took user, which has more elevated privileges. This user can elevate to the root account using sudo -i (with the user's password).

This is a very quick Github writeup.

## Dumping the last three lines of /etc/password and /etc/shadow using tail
<img src=https://github.com/user-attachments/assets/9e5d884d-d962-4af1-9f90-2c66adeaf232 width=65%>

## John The Ripper

* Syntax: john -options _file of choice.txt_
<img src=https://github.com/user-attachments/assets/1e8d45bb-9781-4ca6-8e7f-5e9fd45a92f9 width=65%>

## "Reverse engineering" /etc/shadow using Python
<img src=https://github.com/user-attachments/assets/705a1250-f715-4881-ae05-c3297ffa24cc width=85%>

## Hashcat
* -m = Hash type -- Eg. 1800 for SHA512.
<img src=https://github.com/user-attachments/assets/25b80896-f938-413f-b2ae-dec15f84f735 width=70%>

* Cracked passwords at the end.

![chrome_V9Tsh6yjR0](https://github.com/user-attachments/assets/5e7e3783-8e61-40a7-839a-352f4dd4eabd)

