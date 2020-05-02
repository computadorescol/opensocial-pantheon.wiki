recursos :

cuaderno 10 pagina n° 969 ..instala cion de distribucion open_ social

cuaderno 6 pagina n° 579 ..instalacion de composer..ir a getcomposer.org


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



