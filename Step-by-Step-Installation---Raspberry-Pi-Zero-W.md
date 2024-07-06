These are the instructions on how to install the rrvkb software on a Raspberry Pi. There is a much shorter version for experts at [[Overall Installation Procedure]]

# Requirements

- A Raspberry Pi Zero W
    - It must have Wifi, so a plain Zero with a USB Wifi adapter would probably work
    - It must work as a USB OTG gadget, so it must be a Zero
- A blank MicroSD card
    - 4GB is more than enough
- A computer that can flash the SD card
- A USB cable

# Flash a MicroSD card with Raspbian Lite 

Start the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and insert a blank MicroSD card.

1. Choose Device: Raspberry Pi Zero
2. Choose OS: Raspberry Pi OS (other), Raspberry Pi OS (Legacy, 32-bit) Lite
3. Choose Storage: SDHC card
4. Next
5. Would you like to apply OS customization settings? EDIT SETTINGS
6. Edit settings - GENERAL (see screenshot below)
   1. Set hostname: `rrvkb.local`
   2. Pick a username. This is the account you will use to log in to the pi to configure the software. (I'm using '`bob`' here. Do not use '`root`'.)
   3. Enter a password
   4. Configure wireless LAN
7. Edit settings - SERVICES (see screenshot below)
   1. Enable SSH
   3. Use password authentication
8. Save
9. Would you like to apply OS customization settings? YES
10. All existing data on 'SDHC Card' will be erased. Are you sure you want to continue? YES
11. Tea break!
    - Do not remove the SD card until the task is complete.

![Imager general settings snapshot](imx/pi_imager_general.png)
![Imager services settings snapshot](imx/pi_imager_services.png)

# Install the rrvkb software on the Raspberry Pi

1. Insert the SD card into the Pi.
2. Plug the Pi into your PC's USB port
2. Tea break!
    - It will take a while for the Pi to boot for the first time, and connect to the WiFi.
    - Wait for the Pi's light to show a steady green.
3. `ssh bob@rrvkb.local`
    - Use PuTTY or command-line ssh or any other ssh tool
    - If you cannot connect, wait a couple minutes and try again.
4. Run OS updates
    - `sudo apt update`
    - `sudo apt upgrade`
5. Tea break!
6. Download the deb file to the Pi:
    - `wget https://github.com/glreno/rvkybard/releases/download/Release_1.00/rrvkb-usb-pizero-1.00.deb`
7. Install the deb file
    - `sudo apt install ./rrvkb-usb-pizero-1.00.deb`
        - (the ./ is important, it says to read the file instead of searching the servers!)
        - Say Y to install rrvkb and all dependencies
8. Tea break!
    - It needs time to download the JDK, Tomcat, etc.
9. Reboot!
    - `sudo /sbin/shutdown -r now`
        - The reboot is necessary to install the USB device.
10. Tea break!
    - It takes about a minute for the Pi to boot, Tomcat to start, and the webapp to deploy.

# Test

1. Open a window to type in
2. On your phone or tablet, open the web browser and go to http://rrvkb.local:6502
3. Default PIN is 6502
4. The initial login may take a while
5. Pick a keyboard
6. The initial load of a keyboard will take a minute or so, while the server compiles the jsps
7. Type something, and verify the typing appears on the PC.

# Clean shutdown

Until there is a nice "shut down pi" on the settings menu, you need to ssh in to do a clean shutdown. It is _probably_ OK to just unplug the pi, since the rrvkb software doesn't write anything to the SD card unless you change Settings. But Linux appreciates a clean shutdown.

`sudo /sbin/shutdown -h now`

# Finished!

You can now connect the Pi to any device that can use a USB keyboard.
