# PICO-8
_From https://www.lexaloffle.com/pico-8.php:_
> PICO-8 is a fantasy console for making, sharing and playing tiny games and other computer programs. When you turn it on, the machine greets you with a commandline and simple built-in tools for creating your own cartridges and exploring the PICO-8 cartverse.

[[IMAGES/HUD_PICO8.png]]

# Installing PICO-8
The following will install PICO-8 and make it launchable from within the main menu. Please follow the steps in order to successfully install it:

1. Buy [PICO-8](https://www.lexaloffle.com/pico-8.php?#getpico8) and download the installation files for the Raspberry Pi (*_raspi.zip)
2. Insert SD card into your PC and copy the installation zip into the fat32 partition (this is `/boot/*` on the Pi filesystem).
3. Insert SD card into Pi and power on
4. Either via SSH, or by pluging in a keyboard and pressing `F4` (to exit ES), run the following:
5. `cd Circuit-Gem/extras`
6. `./install_pico-8.sh`
7. The installation should run and end with `[i] INSTALLATION SUCCESSFUL! PLEASE REBOOT OR RESTART ES TO TAKE EFFECT`
8. `sudo reboot` to restart