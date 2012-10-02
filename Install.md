Here are some install instructions. 

## Manual install (terminal)
 
* Open a shell and switch to the Aixada/sql directory
* Logon to your msql client. 
* If you don't have a valid database, create one:  
`>create database myaixada;`  
`>use myaixada;`  

* Source the manual install file:  
`>source aixada_manual_install.sql;`

* Next, open local_config/config.php and update the db_name, db_user, db_password fields with your current settings. Done!

**IMPORTANT NOTE**: This manual install creates a default user (admin) with the default password (admin). After running the sql scripts and editing the config.php file it's a good idea to change the admin password  when you first sign in. You can update your password under My Account > Change Password. 


## Automatic install (web based)
...
