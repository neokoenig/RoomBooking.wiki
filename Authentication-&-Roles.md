### Authentication Notes:

#### Default Administrator Account
When you first install the application, a single default administrator is created, which will enable you login and create further accounts. The application will check for at least one admin user on applicationstart, so if you've emptied the user table, or have no administrators, the default admin will be recreated. It's recommended to delete this default account once you've created your own account (for obvious reasons!)

#### Password hashing, salts and authkeys
When the application starts, it also checks for the existence of /config/auth.cfm - if it doesn't exist, it creates it. auth.cfm contains a simple UUID which is used to encrypt the salts which are stored next to hashed passwords in the database. The idea being that each installation will have it's own auth key, and that you can  invalidate all the passwords in the database by deleting and recreating this key. You may want to store a copy of it somewhere just in case of accidental deletion. Passwords are hashed using SHA-512, and the (decrypted) salt.