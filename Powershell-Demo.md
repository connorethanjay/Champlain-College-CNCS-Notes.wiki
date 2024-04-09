# Powershell demo / introduction
The easiest way to open Powershell is from the Start Menu and typing it in Search, however right-clicking will open a shortcut menu, which allows you to open Powershell, as well as other applications such as (Disk Management). You can also call it in the Command Prompt by entering “powershell”.
## Important Information about Powershell & Commands
You will find that many Linux commands will work in Powershell.  Powershell has "aliases" so commands like ls, pwd, cd ~, history will work on Windows. Powershell is “object-oriented”, meaning that it functions off of calling data by name like an “object”. You can check if an alias exists by typing "alias _insert_command_". 
## Creating an alias
To create your own alias, you would use "Set-Alias -name _alias name_ -value _command name_". In the case of turning ipconfig into ifconfig, it would be "Set-Alias -name ifconfig -value ipconfig". 
## Creating a Powershell profile
To find your profile location, use the $profile command as displayed in the following screenshot. You would also want to test if you have a profile already prior to creating one, as displayed in the second screenshot. The second command creates a new profile.
![image](https://github.com/JeC0nn0r/CNCS-Tech-Portfolio/assets/157050630/7a855101-d093-4616-85eb-277249420255)
![image](https://github.com/JeC0nn0r/CNCS-Tech-Portfolio/assets/157050630/caa002dd-b069-4526-91d7-1dfd797284f5)
***
If you create a profile on a normal workstation (Not a server!) you will need to check your execution policy. The remote-signed policy allows you to run locally created scripts as well as downloaded scripts that have been signed by a trusted publisher. If your execution policy is “Restricted”, you would want to run “Set-ExecutionPolicy RemoteSigned” to enable these scripts.

To edit your profile, you would open it in Powershell ISE using "ise $profile". Once you finish, save your profile using the Floppy Disk “Save Script” icon.
## Functions
A function is multiple lines of code in one batch that can be reused.
* function password([string] $Identity) {
   * Set-ADAccountPassword -Identity "$Identity"-Reset
}
