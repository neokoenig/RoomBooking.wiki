### Installation for 1.1
1. Download https://github.com/neokoenig/RoomBooking/archive/master.zip
1. Unzip the contents of RoomBooking-master into your web root
1. Create a datasource in Railo/ColdFusion administrator called ```roombooking``` (this is the default, and changeable in config/settings.cfm later after the installation);
1. Go to /install/, and check everything is green. This will allow you to create an initial admin user.
1. Delete /install/ when done, and reload your application by visiting ```http://[YOURDOMAIN]/?reload=design&password=roombooking```

### Initial Installation Pre 1.1

1. Download https://github.com/neokoenig/RoomBooking/archive/master.zip
1. Unzip the contents of RoomBooking-master into your web root
1. Create a datasource in Railo/ColdFusion administrator called ```roombooking``` (this is the default, and changeable in config/settings.cfm);
1. Visit the following URL: 
```http://[YOURDOMAIN]/rewrite.cfm?controller=wheels&action=wheels&view=plugins&name=dbmigrate ``` (you should be taken here by default, but just in case!); NB: if your datasource isn't correctly setup this may cause a redirect loop.
1. Select "All non-migrated" from the migrate dropdown and click "Get Migrating!" - this will populate your database with the default tables and default configuration
1. Now reload your application by visiting ```http://[YOURDOMAIN]/?reload=design&password=roombooking``` - you'll see some default locations have been set up. A default Admin user will have been created too.

### Logging in for the first time Pre 1.1

1. Login using ```admin@domain.com```, and ```roombooking100```
1. Go to Settings > Users from the dropdown menu on the top right corner and create a new admin user for yourself 
1. Delete the default Admin user (recommended!) 
1. Go to Settings > Configuration from the dropdown menu on the top right corner and configure each setting appropriately. In particular, make sure you update the error & site email addresses. [NB broken in wheels 1.2RC1]
1. Go to Settings > Locations, and delete the locations there if they aren't appropriate. They're there to give you a starting point. In order for events to display, you'll need at least one location.
1. Lastly, you probably want to change the reloadpassword in config/settings.cfm, and when you're happy with how it's running, change the environment from design to production in config/environment.cfm
