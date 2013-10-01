Some of these are probably superfluous with the introduction of roles and permissions, but they can be handy. You may want to disable the facility for editing settings via the web interface completely (even for administrators etc.) 
 
<table>
	<thead>
		<tr>
			<th>Setting ID</th>
			<th>Default Value</th>
	 
		</tr>
	</thead>
	<tbody>
		<tr>
			<td><strong>allowSettings</strong><br />
			Warning - setting to zero will disable the facility to edit all settings via the web interface, and will only be editable via the database directly, irrespective of individual user permissions.</td>
			<td>1</td>
			
		</tr>
		<tr>
			<td><strong>googleanalytics</strong><br />
			Google Anayltics Tracking Code (format: UA-XXXXX-X), set to UA- to omit</td>
			<td>UA-301302-63</td>
			
		</tr>
		<tr>
			<td><strong>isDemoMode</strong><br />
			Put the board into demo mode</td>
			<td>1</td> 
		</tr>
		<tr>
			<td><strong>sitedescription</strong><br />
			Site Meta Description, appears in site meta tag, and also in RSS/data feeds where appropriate</td>
			<td>Room Booking System</td>
			
		</tr>
		<tr>
			<td><strong>siteEmailAddress</strong><br />
			Main Site email address - used in booking notifications</td>
			<td>bookings@domain.com</td>
			
		</tr>
		<tr>
			<td><strong>sitelogo</strong><br />
			Path or Full URL to your Site Logo, 20px x 20px recommended</td>
			<td>/</td>
			
		</tr>
		<tr>
			<td><strong>sitetitle</strong><br />
			The Main Site Title</td>
			<td>Room Booking System</td>
			
		</tr>
		<tr>
			<td><strong>usejavascriptfromCDN</strong><br />
			Use Javascript Libraries and CSS from CDN where-ever possible; disabling will force usage of only local libraries</td>
			<td>1</td>
			
		</tr>
		<tr>
			<td><strong>version</strong><br />
			Version Number</td>
			<td>1.0</td>
			
		</tr>
		<tr>
			<td><strong>wheelsErrorEmailFromAddress</strong><br />
			Production mode error email address (from) nb currently disabled due to bug in wheels 1.2RC1</td>
			<td>error@domain.com</td>
			
		</tr>
		<tr>
			<td><strong>wheelsErrorEmailSubject</strong><br />
			Production mode error email subject</td>
			<td>[Error - Room Booking]</td>
			
		</tr>
		<tr>
			<td><strong>wheelsErrorEmailToAddress</strong><br />
			Production mode error email address (to) nb currently disabled due to bug in wheels 1.2RC1</td>
			<td>error@domain.com</td>
			
		</tr>
	</tbody>
</table>