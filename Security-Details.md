**YOU ARE ATTACHING AN INTERNET-ACCESIBLE DEVICE AS A KEYBOARD!**

**UNPLUG IT WHEN NOT IN USE!**

### Authentication

When you first go to http://rrvkb.local:6502 you will be asked for a PIN. The default pin is 6502.

### Simultaneous Users

Only one user can be logged in at a time. When you log in, any other users will be logged out. If you are forcibly logged out, the Menu key will turn red, and the Menu will show "Server connection LOST".

This can be changed on the Settings page. Select "Multiple Login Mode" to allow more than one browser to access the keyboard at a time.

### Changing the PIN

The PIN can be changed on the Settings page.

To reset the PIN to the default 6502:
> `sudo rm /var/lib/rrvkb/pin`
> `sudo service restart tomcat8.service`

The file will be recreated when the service restarts.
