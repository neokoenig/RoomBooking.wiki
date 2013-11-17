### Permissions breakdown:

All these permissions can be set per role:

**accessApplication**

Allow access to the application - setting this to false will have the effect of denying to user access to everything except the login system: useful if you want to put the whole thing behind closed doors - set the guest role to 0 to do that.

**accessCalendar**

Allow access to the calendar - slightly gratuitous; you'd probably use the accessApplication permission rather than this one. 
	 
**accessLocations**

Allow access to Locations Editing 

**accessLogfiles**

Allow access to Logfiles - grant with care: the logfile output stores IP addresses and all attempted logins etc. admins only! 

**accessPermissions**
Allow access to Permissions - grant with care: this allows access to edit the permissions matrix via the web interface

**accessSettings**

Allow access to Settings - grant with care: this allows access to edit the settings via the web interface

**accessUsers**

Allow access to User Accounts - grant with care: this allows access to edit all users, and also 'assume user' which allows an administrator to appear to be logged in as a selected user.

**allowAPI**

Reserved for future use - this doesn't exist yet, but will determine which roles can access data via API like functions 

**allowiCal**

Reserved for future use - this doesn't exist yet, but will determine which roles can access iCAL feeds

**allowRoomBooking**

Allow Facility to create events - this is probably the main permission of note: tick to allow a role to create bookings on the calendar.

**allowRSS**

Reserved for future use  - this doesn't exist yet, but will determine which roles can access RSS feeds

**updateOwnAccount**

Allows a user to update their own details - sometimes you may want to restrict who can update their own accounts. 

**viewRoomBooking**

View Room Booking Details - this allows a user to see the actual event details (other than time and title) on the main event modal window: this permission also provides access to the list view, as the list view exposes booking details data.