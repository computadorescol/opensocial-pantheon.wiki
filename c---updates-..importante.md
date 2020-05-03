### Updating Your Site

When using this repository to manage your Drupal 8 site, you will no longer use the Pantheon dashboard

 to update your Drupal version. Instead, you will manage your updates using Composer. Updates can be 

applied either directly on Pantheon, by using Terminus, or on your local machine.


### Update with Terminus

Install Terminus 0.13.4 and the Terminus Composer plugin. Then, to update your site, ensure it is in 

SFTP mode, and then run:

terminus composer update --site=sitename --env=dev

Other commands will work as well; for example, you may install new modules using terminus composer 

require.

### Update on your local machine

You may also place your site in Git mode, clone it locally, and then run composer commands from there. Commit and push your files back up to Pantheon as usual.