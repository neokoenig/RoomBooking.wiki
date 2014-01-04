Since Jan 2014, RSS2 and iCal have been added - these are a bit experimental - would appreciate feedback!

Each user can have a unique key generated for them by an administrator (it's not there by default);
Once an API key is available for that user, and their role allows it, they should be able to access /api/ which will display a list of available feeds. 

Feeds are 'All' (i.e all locations) and then split down by location, so you could have RSS for a specific location if you wanted.

Note that after creating an API key for that user, the user will need to login/out again to be able to use it.

An example URL might look like:

```
http://roombooking.localhost/api/rss2?token=60E093EB25C1E60B6C6334E9DC6DD3DC570A1E7B309B9CEF7555620C7F70823CAE204D4E3F3692030808B278E0AA39B15E77C5ACFAC9E26A4D64ECA0FA30D5AD
```
 