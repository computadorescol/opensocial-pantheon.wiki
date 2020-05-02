recursos :

cuaderno 10 pagina n° 969 ..instala cion de distribucion open_ social

cuaderno 6 pagina n° 579 ..instalacion de composer..ir a getcomposer.org

copiar y pegar en terminal en raiz, todo este script de una :

php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'e0012edf3e80b6978849f5eff0d4b4e4c79ff1609dd1e613307e16318854d24ae64f26d17af3ef0bf7cfb710ca74755a') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"


pasos :


https://github.com/lquessenberry/opensocialonpantheon

ejecutar en terminal, y poner  en modo git  en pantheon...

$ git clone https://github.com/lquessenberry/OpenSocialOnPantheon.git my-site

$ cd my-site

$ composer install

$ composer drupal-scaffold

$ git add -A .

$ git commit -m "web and vendor directory from composer install"

$ git remote set-url origin ssh://ID@ID.drush.in:2222/~/repository.git

$ git push --force origin master



