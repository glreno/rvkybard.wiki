# Key Trouble

## Unresponsive edge keys

Keys at the edge of the screen may appear behind the phone's UI controls. The only fix is to zoom and scroll.

## Stuck keys

If there is a hiccup in communications, the Pi may miss a key release. To force it to release all keys, press the "Menu" key.

# Hardware trouble

## Wrong USB port

There are two USB ports on the Raspberry Pi Zero, "USB" and "PWR IN". You must use the "USB" port for this application. Both ports can provide power to the Pi, but only the "USB" port handle USB data.

## No green light on Raspberry Pi

The Pi is off. Plug it in again.

## Unable to contact

The Pi takes a couple minutes to boot, and then start the server. So try again in a couple minutes. The Pi's light should be steady green when it is ready.

# Network trouble

My iPhone can connect to http://rvkybard.local:6502 with no difficulty, but my Samsung tablet cannot. I get this error message:

> `This site can't be reached. rvkybard's DNS address could not be found.`

In this case, I have to use the IP address to connect to the pi: http://192.168.1.27:6502

The '192.168.1.27' is my IP address, yours will be different.

There are several ways to find the IP address:

1. Ping from any machine on the network:
    * `ping rvkybard.local`
    * If that gives you a ridiculous IPv6 address, use the -4 flag
    * `ping -4 rvkybard.local`
2. ssh to the pi itself and ask. The usual commands for finding the address are:
    * `hostname -I`
    * `ip a`
    * `/sbin/ifconfig`
3. Check your router's admin pages. There is probably an IP list in there someplace. (This one is in the "if you don't already know how, I can't help you" category.)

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
