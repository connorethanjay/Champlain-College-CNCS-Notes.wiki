# Mapping a Network share using a GPO
Took me a while to get done as I forgot to allow domain computers to read the GPO (but not apply the GPO). This documentation will be short as this lab was not of much new substance other than GPO drive mapping.

Navigate through the following:
* User Configuration → Policies → Preferences → Windows Settings → Drive Maps
* In our case, our file server is fs01-connor, and our shared folder is "Sales" so we will mount it as such "\\fs01-connor\sales"
* Enable reconnect for persistent drive map when logging back in, assign drive letter (S in our case).
* ![Screenshot 2024-03-05 at 9 46 20 PM](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/72536afc-53f5-439c-87b6-10ed3674e407)

Be sure to enable Domain Computers to read the GPO! Otherwise it will not function. Rookie mistake but it is one I made.