# Sysadmin - A deeper look at DNS
## TCP or UDP?
* DNS uses both. UDP for the majority of it's traffic. UDP is quicker and does not need an ensured connection to function.
* DNS uses TCP as a backup when UDP is unavailable. TCP needs a handshake connection to function and TCP is also slower.
