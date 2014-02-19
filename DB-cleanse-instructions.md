Here's what I did when I cleaned up my db and installed a new rpints version:
```
To load a new update:
1. Clean up database:
a. Go to raspberry Pi terminal and type: mysql --user=your_username --password=your_password
b. and do this: DROP DATABASE IF EXISTS raspberrypints;
c. Then, clean up www folder, type: sudo rm -R /var/www/*
2. Open WinSCP window
a. Clear the /var/www contents
b. Copy the new build from the left window to right window in the /var/www folder
c. If you want to load your own test data instead of the default test_data.sql, delete the sql/test_data.sql file and copy over your own test_data.sql file.
3. Set folder permissions:
a. On the WinSCP window, on the right panel, select "admin" and "includes" folders.
b. Right click and go to properties. Set the box "octal" to 0777.
c. Check the box "set group, owner, and permissions recursively"
d. Click ok
4. Install Rpints software:
a. Navigate to http://YOUR_IP_HERE/install
b. Populate fields as you did in the original install
5. Verify your RaspberryPints install:
a. Open the taplist http://YOUR_IP_HERE/index.php
b. Open admin http://YOUR_IP_HERE/admin/index.php
```