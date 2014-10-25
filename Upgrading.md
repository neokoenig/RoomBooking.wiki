Upgrading from previous installations should be fairly painless.

#### File system:
Assuming you've setup your installation via git, then you should be able to merge in the latest master branch as required. If you've not been using source control, then it's easiest to replace the entire installation, taking note of the following files:

**/config/auth.cfm** - this is generated per installation, so take care not to delete it. if using git this should remain untouched as it's in the main gitIgnore file.

**/config/settings.cfm** - if you've changed the default datasource, you may want to take note of what to change it back to. Also check for the reload password, as hopefully you've changed it from the default.

**/stylesheets/custom.css** - if you've made any additions to this file, take note of them.

#### Database:
Pre 1.1:
All database changes are done via the DBMigrate plugin: ensure your site is in design mode and then click on DBMigrate in the footer: click "Get Migrating!" to patch your database to the latest version if required. This should be done/check on all releases.

Version 1.1:
DBMigrate removed - run the .sql file in /install/

#### Restart

Don't forget to restart your application using ?reload=production&password=YOURRELOADPASSWORD after changing anything.