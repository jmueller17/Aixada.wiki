Here are some install instructions. ([Spanish](https://github.com/jmueller17/Aixada/wiki/Instalaci%C3%B3n))

## Manual install (terminal)
 
* Open a shell and switch to the Aixada/sql directory
* Logon to your msql client. 
* If you don't have a valid database, create one:  
`>create database myaixada;`  
`>use myaixada;`  

* Source the manual install file:  
`>source aixada_manual_install.sql;`

* Next, make a copy of local_config/config.sample.php and rename it to config.php Open your local copy and  update the db_name, db_user, db_password fields with your current settings. 

* Make sure the following folders have write access:   
 `local_config/dbBkups/`   
 `local_config/reports/`  
 `local_config/orders/`   
 `local_config/export/`   
 `local_config/upload/`  

Done!

**IMPORTANT NOTE**: This manual install creates a default user (admin) with the default password (admin). After running the sql scripts and editing the config.php file it's a good idea to change the admin password  when you first sign in. You can update your password under My Account > Change Password. 



## Manual install (remote host, phpMyAdmin based)
If you don't have access to a terminal window a second option consists of installing manually via a web-based interface to the database such as phpMyAdmin. This is a bit more laborous but still works. 

* Download all files to your computer. Edit local_config/config.php file and update the db_name, db_user, db_password fields with your current settings. Now upload all files to your remote host with sFTP (if you use plain FTP the symbolic links will get lost. See below).
* Open your phpMyAdmin interface, choose the database where you want to install Aixada and start to import the following files: 
`sql/aixada.sql`    
`sql/setup/aixada_insert_defaults.sql`    
`sql/setup/aixada_insert_default_user.sql`   
`sql/setup/aixada_queries_all.sql`   

* Make sure the following folders have write access (with FileZilla for example right-click on the corresponding folder and select File Permissions.. from the context menu):   
 `local_config/dbBkups/`   
 `local_config/reports/`  
 `local_config/orders/` 


If your host does not support SFTP you need to rename the following files since the symbolic links that point to them have been lost (to check if the symbolic links got uploaded simply point your browser to the directory where you installed Aixada and see if the page is formatted or not). If pages look strange, rename the following files:

1. `js/jquery/jquery-1.7.1.min.js -> js/jquery/jquery.js`
2. `js/jqueryui/jquery-ui-1.8.20.custom.min.js -> js/jqueryui/jqueryui.js`
3. `css/ui-themes/redmond/jquery-ui-1.8.20.custom.css -> css/ui-themes/redmond/jqueryui.css`
4. `css/ui-themes/start/jquery-ui-1.8.20.custom.css -> css/ui-themes/start/jqueryui.css`
5. `css/ui-themes/ui-lightness/jquery-ui-1.8.20.custom.css -> css/ui-themes/ui-lightness/jqueryui.css`
6. `css/ui-themes/smoothness/jquery-ui-1.8.20.custom.css -> css/ui-themes/smoothness/jqueryui.css`

Now you should be able to logon with the default user "admin" and default password "admin". Be sure to change your password straight away: My Account > Change Password.



## Automatic install (web based)
Forthcoming: Using the install.php file ...


## Known issues
* MySQL stack trace error: MySQL needs a bigger stack trace than the default value contained in many installs due to the stored procedures. Solution: augment the stack trace in the MySQL configuration file "my.cnf".   Open "my.cnf", and set:   
`thread_stack=256K`  
Restart your MySQL client and that's it. 