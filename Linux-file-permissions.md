# Linux File Permissions
Simple enough, right?
## Adding users and groups
* Useradd is the command I typically use to add users.
   * Options such as -G specify groups to apply, while -m can create a home directory.
* Groupadd is the command I use for adding groups.
## Modifying ownership and permissions
* chmod - Changes permissons of the current user or group (how I've seen it used)
* chown - Sets ownership of the file, can be done by user:group for any user/group.
* setfacl - Sets permissions for specific users without changing ownership
## Viewing permissions
* getfacl - Getfacl displays all permissions that you have set. In my case for marketing, I gave Bob the ability to open and view the file, and Fred the ability to view, open, and modify the file.
* ![image](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/e949b4f0-2428-46a5-bed0-e844016eed89)
* ![Screenshot from 2024-02-12 17-42-10](https://github.com/JeC0nn0r/CNCS-Portfolio-2021-2027/assets/157050630/87ac00ba-06bc-431a-a564-84e1ead83cd5)
