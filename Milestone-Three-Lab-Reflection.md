I had previously set up a vSphere environment in the Commonality Lab, as I am proceeding to develop my capstone. I took some time to deploy both OPNSense and PFSense in order to evaluate which one I would like to use, and decided on OPNSense. This may or may not have been a poor decision, since adding or changing an interface will wipe your configuration (if not installed) or restarts the VM (if installed).


I configured most of the firewall rules I could configure alongside the VMs during the time period, but by the time I got everything settled, OPNSense needed the drive to be extended or the web interface would not load (CSRF issue due to the lack of storage). I extended the drive, then finished up configuring all of the firewall rules.

Attached video link : https://drive.google.com/file/d/1F-n49xEsk8x08Igq7LCQnsv4QWJd6iWA/view?usp=sharing