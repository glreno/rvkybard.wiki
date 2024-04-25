# Server trouble

## Wrong USB port

There are two USB ports on the Raspberry Pi Zero, "USB" and "PWR IN". You must use the "USB" port for this application. Both ports can provide power to the Pi, but only the "USB" port handle USB data.

## No green light on Raspberry Pi

The Pi is off. Plug it in again.

## Unable to contact

The Pi takes a couple minutes to boot, and then start the server. So try again in a couple minutes. The Pi's light should be steady green when it is ready.

# Logging

For further debugging, ssh in to the pi and check /var/log/tomcat8/catalina.out

There's not likely to be a whole lot there, logging is very restricted by default.
To enable debug logging, edit the file `/etc/tomcat8/logging.properties`
and change these line (31 and 46):

> `2localhost.org.apache.juli.AsyncFileHandler.level = WARN`

> `org.apache.catalina.core.ContainerBase.[Catalina].[localhost].level = WARN`

to

> `2localhost.org.apache.juli.AsyncFileHandler.level = DEBUG`

> `org.apache.catalina.core.ContainerBase.[Catalina].[localhost].level = FINE`

and restart tomcat:

> `systemctl restart tomcat8.service`

There will be additional logging in /var/log/tomcat8/localhost.YYYY-MM-DD-log

# Key Trouble

## Unresponsive edge keys

Keys at the edge of the screen may appear behind the phone's UI controls. The only fix is to zoom and scroll.

## Stuck keys

If there is a hiccup in communications, the Pi may miss a key release. To force it to release all keys, press the "Menu" key.