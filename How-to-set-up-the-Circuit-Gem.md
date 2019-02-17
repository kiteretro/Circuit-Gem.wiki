1. Turn the power switch "OFF" then plug a Micro USB cable into the Circuit Gem and check that the "PG" LED comes on

2. Turn the power switch "ON" and check that the status LEDs come on then turn the power switch "OFF"

3. Unplug the Micro USB cable then plug in the battery (WARNING: USING A CONNECTOR WITH THE WRONG PIN-OUT WILL BREAK THE CIRCUIT GEM)

4. Turn the power switch "ON" and check that the status LEDs come on

5. Plug in the Micro USB cable and check that the "CHRG" and "PG" LEDs come on

6. Cover the exposed metal of the Raspberry Pi Zero’s Micro USB port using 2 pieces of Kapton tape then tin the solder pads

7. Lightly tin the Circuit Gem’s solder pads using a tiny amount of solder

8. Place the Raspberry Pi Zero onto the lightly tinned solder pads then solder the Micro USB port’s solder pads

9. Solder the Raspberry Pi Zero’s GPIO holes ensuring that the solder melts into the holes and connects to the tinned solder pads. This is achieved by using a healthy amount of solder and holding the soldering iron on the hole for at least 10 seconds

10. Using a multimeter, check the resistance of the speaker reads between 7-10 Ohms

11. Solder the speaker to the Circuit Gem then stick it to the Raspberry Pi Zero using double-sided tape

12. Plug in the LCD then the Micro USB cable. Turn the power switch "ON" and wait for the backlight to come on

13. Download the [Circuit Gem Software](https://github.com/kiteretro/Circuit-Gem/releases) then use Win32 Disk Imager to write it to an SD card. Open the `config-cs.txt` file using "Notepad++" then change `#MODE=TESTER` to `MODE=TESTER`

14. Insert the SD card then turn the power switch "ON". Once fully booted check that all of the tests have passed

15. Turn the power switch "OFF" and wait for the configuration menu to appear

16. Press the "sleep" button and wait for the Circuit Gem to shut down