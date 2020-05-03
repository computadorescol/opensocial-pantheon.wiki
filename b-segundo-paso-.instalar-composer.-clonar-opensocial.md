recursos :

cuaderno 10 pagina n° 960 y 969 ..instalacion de distribucion   open_ social

cuaderno 6 pagina n° 579 ..       instalacion de composer..   ir a getcomposer.org

copiar y pegar en terminal en raiz, todo este script de una :

php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('sha384', 'composer-setup.php') === 

'e0012edf3e80b6978849f5eff0d4b4e4c79ff1609dd1e613307e16318854d24ae64f26d17af3ef0bf7cfb710ca74755a') { 

echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo 

PHP_EOL;"

php composer-setup.php

php -r "unlink('composer-setup.php');"


cuando finaliza esta descarga , escribo en el prompt ,

    >  php composer.phar

y el **outpout** es asi : 
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ php -r "if (hash_file('sha384', 'composer-setup.php') === 'e0012edf3e80b6978849f5eff0d4b4e4c79ff1609dd1e613307e16318854d24ae64f26d17af3ef0bf7cfb710ca74755a') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
Installer verified
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ php composer-setup.php
All settings correct for using Composer
Downloading...

Composer (version 1.10.5) successfully installed to: /home/ubuntu40/composer.phar
Use it: php composer.phar

ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ php -r "unlink('composer-setup.php');"
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ composer --version
PHP Warning:  require(Composer/autoload.php): failed to open stream: No such file or directory in /usr/bin/composer on line 8
PHP Fatal error:  require(): Failed opening required 'Composer/autoload.php' (include_path=':/usr/share/kopano/php') in /usr/bin/composer on line 8
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ composer.phar
composer.phar: orden no encontrada
ubuntu40@ubuntu40-Dell-System-XPS-L502X:~$ php composer.phar


   ______
  / ____/___  ____ ___  ____  ____  ________  _____
 / /   / __ \/ __ `__ \/ __ \/ __ \/ ___/ _ \/ ___/
/ /___/ /_/ / / / / / / /_/ / /_/ (__  )  __/ /
\____/\____/_/ /_/ /_/ .___/\____/____/\___/_/
                    /_/


Composer version 1.10.5 2020-04-10 11:44:22  y  

lo volvemos GLOBALLY

mv composer.phar /usr/local/bin/composer

si no deja..necesita sudo 

              sudo mv composer.phar /usr/local/bin/composer

listo composer y globallly.


los pasos de ## **opensocial** son  :


        https://github.com/lquessenberry/opensocialonpantheon

ejecutar en terminal de ubuntu 18.04,

iniciar en pantheon NEW SITE , esperar 2 minutos  y poner  en modo **git**  en pantheon...

en terminal 

$ git clone https://github.com/lquessenberry/OpenSocialOnPantheon.git my-site

$ cd my-site

$ composer install

$ composer drupal-scaffold

$ git add -A .

$ git commit -m "web and vendor directory from composer install"

$ git remote set-url origin ssh://ID@ID.drush.in:2222/~/repository.git 

       de esta forma : git remote set-url origin  ssh://codeserver.dev.c330c55a-6f6c-4ecc-92b7-

       becc8ad09b2f@codeserver.dev.c330c55a-6f6c-4ecc-92b7-becc8ad09b2f.drush.in:2222/~/repository.git 
 



$ git push --force origin master

    fin comandos

ayuda :        para cada site ó proyecto  cambia el id@id

ayuda :       Replace `my-site` with the name that you gave your Pantheon site, 

ayuda  :      and replace        **ssh://ID@ID.drush.in:2222/~/repository.git** 

ayuda :       with the URL from the **middle** of the SSH   clone   URL from the 

ayuda :      Connection Info popup dialog on your pantheon dashboard.


## # despues de estos comandos voy al dashboard y cambio a modo **SFTP** 

y visit ## development site

y aparece el instalador de Drupal 8 ...

elijo idioma español e inicia la instalacion (nota : en la anterior instalacion aparecia la opcion

de : opensocial 8.x -1.x, pero  en esta inició de una la instalacion de Opensocial.)

la duracion de la instalacion es de unos 4 minutos.

nota 1 . en la ultima parte de la instalacion de los modulos aparece un :Warning ,,en color rojo..

        simplemente hacer click en el unico enlace que hay y que es la pagina de error y sola la 

         instalacion continua y en 1 minuto mas ya está completada. ok. 
