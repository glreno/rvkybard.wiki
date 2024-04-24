**YOU ARE ATTACHING AN INTERNET-ACCESIBLE DEVICE AS A KEYBOARD!**

**UNPLUG IT WHEN NOT IN USE!**

### Authentication

When you first go to http://rvkybard.local:6502 you will be asked for a PIN. The default pin is 6502.

Only one user can be logged in at a time. When you log in, any other users will be logged out. If you are forcibly logged out, the Menu key will turn red, and the Menu will show "Server connection LOST".

### Changing the PIN

As of 0.06, it is not possible to change the PIN.

To reset the PIN to the default 6502:
> `sudo rm /var/lib/rvkybard/pin ; sudo service restart tomcat8.service`

The file will be recreated when the service restarts.