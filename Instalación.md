Instrucciones de instalación en español (mira las instrucciones más completas en [inglés](https://github.com/jmueller17/Aixada/wiki/Installation))

***

# Instalación manual en Terminal

* Abre una ventana de Terminal y ve al directorio Aixada/sql
* Accede a tu cliente de mySQL
* Crea una base de datos con estos parámetros:

  `>create database myaixada;`  
  `>alter database myaixada character set utf8 collate utf8_general_ci;`  
  `>use myaixada;`  

* Ejecuta el comando _source_ en el archivo de instalación manual:

  `>source aixada_manual_install.sql;`

* A continuación, haz una copia de local_config/config.sample.php; cambia el nombre a config.php. Abre ese mismo archivo local_config/config.php y actualiza los campos db_name, db_user, db_password con los parámetros de la base de datos que vas a usar.
* Comprueba que los siguientes directorios tengan permiso de escritura:

 `local_config/dbBkups/`   
 `local_config/reports/`  
 `local_config/orders/`  
 `local_config/export/`  
 `local_config/upload/`  

¡Ya está!

**ATENCIÓN**: este método de instalación manual crea un usuario por defecto (admin) con la contraseña 'admin' sin comillas. Tras ejecutar los scripts de SQL y editar el archivo config.php deberías cambiar la contraseña de este usuario al acceder por primera vez. Esta opción se encuentra en el menú Mi cuenta -> Cambia la contraseña.

# Instalación manual (host remoto usando phpMyAdmin)

Si no tienes acceso a la ventana de Terminal, otra opción es realizar la instalación manual desde una interfaz web como phpMyAdmin. Es algo más lento, pero da el mismo resultado.

* Descarga todos los archivos de instalación a tu ordenador.
* Edita el archivo local_config/config.php y actualiza los campos db_name, db_user, db_password con los parámetros de la base de datos que vas a usar. 
* A continuación, carga todos los archivos al servidor con un cliente que admita sFTP, ya que si usas  FTP normal, los enlaces simbólicos se perderán. Más abajo se explica cómo solucionar este problema con la transmisión por FTP.

* Accede a phpMyAdmin, selecciona la base de datos donde quieres instalar Aixada:  
  * En la pestaña *Opciones* cambia la opción *Cotejamiento* a `utf8_general_ci`

  * Importa los siguientes achivos:  
   `sql/aixada.sql`    
   `sql/setup/aixada_insert_defaults.sql`    
   `sql/setup/aixada_insert_default_user.sql`   
   `sql/setup/aixada_queries_all.sql`   

* Comprueba que los siguientes directorios tengan permiso de escritura. En el cliente de FTP FileZilla, haz clic derecho sobre el directorio y selecciona la opción Permisos de archivo:

   `local_config/dbBkups/`   
   `local_config/reports/`  
   `local_config/orders/` 

Si tu servidor no es compatible con sFTP tienes que renombrar algunos archivos ya que los enlaces simbólicos se pierden al cargarlos por FTP normal. En caso de duda, abre el navegador de Internet y ve al directorio de instalación de Aixada. Si la página no se muestra correctamente con un cuadro de inicio de sesión, renombra los siguientes archivos:

1. `js/jquery/jquery-1.7.1.min.js -> js/jquery/jquery.js`
2. `js/jqueryui/jquery-ui-1.8.20.custom.min.js -> js/jqueryui/jqueryui.js`
3. `css/ui-themes/redmond/jquery-ui-1.8.20.custom.css -> css/ui-themes/redmond/jqueryui.css`
4. `css/ui-themes/start/jquery-ui-1.8.20.custom.css -> css/ui-themes/start/jqueryui.css`
5. `css/ui-themes/ui-lightness/jquery-ui-1.8.20.custom.css -> css/ui-themes/ui-lightness/jqueryui.css`
6. `css/ui-themes/smoothness/jquery-ui-1.8.20.custom.css -> css/ui-themes/smoothness/jqueryui.css`

A partir de este momento podrás acceder a la aplicación con el usuario "admin" y la contraseña "admin" (ambos sin comillas). **Recuerda:** lo primero que debes hacer es cambiar la contraseña de este usuario. Esta opción se encuentra en el menú Mi cuenta -> Cambia la contraseña.

# Instalación automática (vía web)

En desarrollo. Se usará el archivo install.php.

# Posibles problemas

Mensaje de error:
MySQL stack trace error: MySQL needs a bigger stack trace than the default value contained in many installs due to the stored procedures. 

Solución: incrementa la memoria asignada a _stack trace_ en el archivo de configuración de mySQL "my.cnf". Abre "my.cnf" y cambia lo siguiente:

`thread_stack=256K`  

Reinicia el cliente mySQL y listo.

# Envío de correos

Para que el sistema envía correos de notificacion (lo hará a través de php) deberán estar configuradas dos variables en el local_config/config.php

$internet_connection=true

$email_orders=true