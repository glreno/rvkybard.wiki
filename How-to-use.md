# Connecting the Raspberry Pi to a device

Use a standard USB A-MicroB data cable.

There are two USB ports on the Raspberry Pi Zero, "**USB**" and "**PWR IN**". You must use the "**USB**" port for this application. Both ports can provide power to the Pi, but only the "USB" port handles USB data.

Plug the other end of the cable to any USB-A port on the device you want to control.

Depending on hardware, the Pi may boot before you turn the device on. This is fine. It should not matter what order the device and the pi are started.

# Selecting a keyboard

Each keyboard layout will have variants for different emulators or hardware. This is necessary because different emulators internally remap keys differently. (e.g., the Atari 'start' button can be mapped to F1, F2, or F7)  Be sure to pick the correct variant.

# Settings

Below the keyboard list is a button to access the Settings page.

## Key click sensitivity

rrvkb is designed to work with a phone or tablet, and so by default the keys read the touchscreen. This does not work well on a desktop browser. Change the setting to "Mouse" to use the mouse.

## Security

See [[Security Details]]


# The Menu Key

In addition to showing a menu, the menu key has two other purposes:
* The menu key will be highlighted if your phone loses contact with the Pi or the Pi loses contact with the computer.
* Pressing the menu key forces the Pi to send 'all keys up'. In case of stuck keys, press the menu key.

![snapshot of popup menu](imx/popupmenu.0.06.png)

* The menu shows the status of the connection between the your phone, the Pi, and the computer.
* The menu shows the status of CAPS LOCK, NUM LOCK, and SCROLL LOCK.
* The **Main Menu** button takes you back to the keyboard selection screen
* The **Logout** button takes you back to the login screen
* The **Close** button returns you to the keyboard
