These are the instructions on how to install the rvkybard software on a Raspberry Pi. There is a much shorter version for experts and [[Overall Installation Procedure]]

### Flash a MicroSD card with Raspbian Lite 

Start the Raspberry Pi Imager and insert a blank MicroSD card.

1. Choose Device: Raspberry Pi Zero
2. Choose OS: Raspberry Pi OS (other), Raspberry Pi OS (Legacy, 32-bit) Lite
3. Choose Storage: SDHC crd
4. Next
5. Would you like to apply OS customization settings? EDIT SETTINGS
6. Edit settings - GENERAL
   1. Set hostname: `rvkybard.local`
   2. Pick a username. This is the account you will use to log in to the pi to configure the software. (I'm using '`bob`' here. Do not use '`root`'.)
   3. Enter a password
   4. Configure wireless LAN
7. Edit settings - SERVICES
   1. Enable SSH
   3. Use password authentication, and enter a password.
8. Save
9. Would you like to apply OS customization settings? YES
10. All existing data on 'SDHC Card' will be erased. Are you sure you want to continue? YES
11. Tea break!
    - Do not remove the SD card until the task is complete.

### Install the rvkybard software on the Raspberry Pi

17. Insert the SD card into the Pi. Plug the Pi into PC's USB port
18. Tea break!
    - It will take a while for the Pi to boot for the first time, and connect to the WiFi.
19. ssh bob@rvkybard.local
20. Verify that the Pi is up and running
21. Download the deb file to the Pi:
    - wget https://github.com/glreno/rvkybard/releases/download/Release_0.06/rvkybard-usb-pizero-0.06.deb
    - scp rvkybard-usb-pizero-0.06.deb bob@rvkybard.local:
22. Install tomcat8
    - sudo apt install tomcat8
        - Say Y to install tomcat8 and all dependencies
        - The rvkybard installer has tomcat8 as a dependency and can install it itself, but doesn't set the correct permissions if tomcat8 isn't preinstalled.
22. Install the deb file
    - sudo apt install ./rvkybard-usb-pizero-0.06.deb
        - (the ./ is important, it says to read the file!)
        - Say Y to install rvkybard and all dependencies
23. Tea break!
    - It needs time to download the JDK, Tomcat, etc.
24. Reboot!
    - sudo /sbin/shutdown -r now
        - The reboot is necessary to install the USB device.
24. Tea break!
    - It takes about a minute for the Pi to boot, Tomcat to start, and the webapp to deploy.
25. Test
    25. Open a window to type in
    26. On your phone, go to http://rvkybard.local:6502
    26. Default PIN is 6502
    27. Pick a keyboard
    28. Type something
31. You can now connect the Pi to any device that can use a USB keyboard.
