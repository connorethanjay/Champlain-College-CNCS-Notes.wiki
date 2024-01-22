# Sysadmin - Server 2019, ADDS, and DNS Configuration | January 22nd 2024
## Windows Server
* Server Manager - A dedicated application / management console used for a heads-up view of your server and accessing your server-roles
* Server Roles - A group or set of software that allows a server to perform a given operation, such as Active Directory Domain Services, allowing for registration and management of many computers, groups, and users.
* Group Policy - In comparison to Active Directory (Users and Computers), Group Policy is used to create and enforce rules and restrictions on users, computers, and groups by applying "GPOs" or "Group Policy objects".
## Active Directory Domain Services Hierarchy
* Forest and Trees - A forest is the highest level of organization within Active Directory. In comparison, a Tree may be a subdomain of that. Let's make up a domain name.
   * Connor.org and Morgan.org will be the example.
   * If both Connor.org and Morgan.org have sub-domains like sales.connor.org, those subdomains are Trees, while the main domains are forests.