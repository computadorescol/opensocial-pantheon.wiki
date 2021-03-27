

6:55 pm                     "INICIO DE SOLVED !!!!   SOLVED  
detengo drupaltraining asi : ddev stop y repito linea 726  (el output va hasta linea 1060)

escribo :  `composer create-project goalgorilla/social_template:dev-master DIRECTORY --no-interaction`

que es el script del https://github.com/goalgorilla/social_template/blob/master/README.md  y 
 Composer will create a new directory called DIRECTORY
   si descarga los files.  composer.json que es el que se necesita..
y me cambio a DIRECTORY..

            ahora hago   :  cd DIRECTORY

  y                  escribo  : ddev config 

en el nombre del project  escribo : misocial (este es el nombre que le di. puede ser medicos , sicologos)

y luego escribo                : ddev start desde $DIRECTORY .
y en 1 minuto aparece "succesfully started misocial"
project can be reached at http://misocial.ddev.site

el output de este proceso hasta aqui es asi :

disco120-Aspire-5733Z:~$        cd DIRECTORY

disco120@disco120-Aspire-5733Z:~/DIRECTORY$ `ddev config`

This project root /home/disco120/DIRECTORY already contains a project named consultas2. 

You may want to remove the existing project with "ddev stop --unlist consultas2"

disco120@disco120-Aspire-5733Z:~/DIRECTORY$ ddev stop --unlist consultas2

unable to create project at project root '/home/disco120/consultas': project root /home/disco120/consultas does not 

exist

Project consultas2 has been stopped.

disco120@disco120-Aspire-5733Z:~/DIRECTORY$ `**ddev config**`

Creating a new ddev project config in the current directory (/home/disco120/DIRECTORY) 

Once completed, your configuration will be written to /home/disco120/DIRECTORY/.ddev/config.yaml
 
Project name (DIRECTORY): "misocial

The docroot is the directory from which your site is served.
This is a relative path from your project root at /home/disco120/DIRECTORY 
You may leave this value blank if your site files are in the project root 

Docroot Location (html): 

Found a drupal8 codebase at /home/disco120/DIRECTORY/html. (aqui es donde ddev informa que si ha hallado un codigo 

PHP)

Project Type [backdrop, drupal6, drupal7, drupal8, drupal9, laravel, magento, magento2, php, shopware6, typo3, 

wordpress] (drupal8): drupal8

Ensuring write permissions for misocial 

No settings.php file exists, creating one 

Existing settings.php file includes settings.ddev.php 

Configuration complete. You may now run 'ddev start'. 

disco120@disco120-Aspire-5733Z:~/DIRECTORY$ ddev start

Starting misocial... 

Pushed mkcert rootca certs to ddev-global-cache/mkcert 

Running   Command=ip address show dev docker0

Creating volume "misocial-mariadb" with default driver 

Building db 

Building web 

Creating ddev-misocial-db ... done

Creating ddev-misocial-web ... done

Creating ddev-misocial-dba ... done
 
Creating ddev-router ... done
 
Ensuring write permissions for misocial 

Ensuring write permissions for misocial 

Existing settings.php file includes settings.ddev.php 

Successfully started misocial 

Project can be reached at https://misocial.ddev.site https://127.0.0.1:49188 

disco120@disco120-Aspire-5733Z:~/DIRECTORY$ ddev launch

FIN output
al ir al browser aparece la pantalla del instalador de Drupal 8  con Opensocial version 10.0.1
elijo idioma : español
aviso : 
Drupal ya está instalado

    Para iniciar de nuevo, debe limpiar su base de datos existente y copiar default.settings.php a settings.php.
    Para actualizar una instalación existente, proceda a actualizar script.
    Ver tu sitio existente.(este es un link) 

(internet se detuvo, por eso el aviso)
voy a Sublime text y solo aparece la carpeta /consultas pero vacia sin contenido.
7:30  
era que faltaba aun por instalar, 
(nota aqui continua el proceso de instalacion  ya que internet se habia detenido y por eso lo del aviso)
entonces me **devolvi hasta la pagina del "instalador** y continué..
aparece : install optional modules..  eleji algunos..continuar..
y ahora aparece si : INSTALANDO OPENSOCIAL..
 y esta la barra de avance mostrando como va...  son las 7: 45 pm  7:56 100% d 133 mdls sntalads  nca la tadccn d sañl


usuario :   carl0s
passw   :   d702d702
 8 pm   actualiza traducciones y 8:03 pm lanza el site en la pagina donde estaba haciendo las traducciones.
LISTO  !!!  LISTO !!!
ya est el site en mi local environment...😀😄
 hasta aqui sta crriendo en ddev solo misocial. drupaltraining esta detenido. ok

             RESUMEN  DE COMO INSTALAR OPENSOCIAL VERSION 10.0.1 EN DDEV
PASO 1 :composer create-project goalgorilla/social_template:dev-master DIRECTORY --no-interaction
PASO 2 : cd DIRECTORY
        y escribo  : ddev config 
PASO 3:             ddev start
PASO 4	:           ddev launch     
PASO 5 :     drupal > instalacion normal
 esos son los pasos..

bien reviso lo que hay..
a mano izquierda en forma vertical el menu en español..tengo que entender que significa en español.
el menu de home explore sigue en idioma ingles.
veo el source code ..no tiene el twig debug..debo configurarlo antes de hacer la imagen en sda14.
tarea: hacer aparecer el site misocial en Sublime text ,para si configurar el twig debug.