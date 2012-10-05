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
Using the install.php file is forthcoming...


## Known issues
* MySQL stack trace error: MySQL needs a bigger stack trace than the default value contained in many installs due to the stored procedures. Solution: augment the stack trace in the MySQL configuration file "my.cnf".   Open "my.cnf", and set:   
`thread_stack=256K`  
Restart your MySQL client and that's it. 


