### Upgrading from 1.x -> 1.1
 
#### Files:
  - backup all files & data!
  - move `config/auth.cfm` somewhere safe
  - delete/replace all core files & directories with 1.1 package
  - move `config/auth.cfm` back
  - update `config/settings.cfm` if changed (i.e datasource name)
  - add error handling email address in `config/production/settings.cfm`
 - NB: You may have to manually delete /plugins/dbmigrate/ & /db/
  
#### Data:
  - Easiest way is to make sure you've got `events`, `users`, `locations`, `logfiles` somewhere safe
  - Delete all tables
  - Run /install/roombooking.sql
  - Replace `events`, `users`, `locations`, `logfiles` with your originals (the structure for those tables hasn't changed)
  - go to root and reload the application; update permissions & settings to suit.
 

#### Restart

Don't forget to restart your application using ?reload=production&password=YOURRELOADPASSWORD after changing anything.