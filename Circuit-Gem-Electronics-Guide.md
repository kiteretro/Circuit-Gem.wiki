# Overview
This small guide will walk you through the basic steps of how the electronics work for the Circuit Gem. The actual plastic hardware case used is pretty much open ended and entirely up to you, but there are guides on the right hand menu that will help in those areas. This section is specifically about the board and electronics.

# BATTERY POLARITY WARNING
```diff
- PLUGGING THE BATTERY IN THE WRONG WAY ROUND WILL CAUSE THE CHARGER TO BURN OUT
```
BEFORE plugging in a battery, check that the RED cable meets to the "+" of the connector, and the BLACK cable meets to the "-" of the connector. Plugging a cable in with the incorrect polarity will destroy the charging part of the Circuit Gem and this is not covered under the 30 day warranty.

# Tools Needed
The following would be REALLY useful to have, and I would not recommend to continue without them:
* Kapton tape (electrical tape is NOT good enough)
* Double sided sticky tape
* Double sided foam tape
* Screwdrivers/tools
* Digital Multimeter (seriously, they're cheap, I recommend on a budget the `ANENG AN8008`)
* Soldering iron
* Hot air reflow station (not required, but makes it a lot easier, e.g. `ATTEN 858D`)
* Flux (e.g. `tacky flux` is great)
* USB micro Cable
* Dremel/rotary tool
* Files, drills, etc
* Sharp knife

# Parts Already Included
The following parts come with the kit, you can change them out if need be but they are all tested to be working:
* Circuit Gem main PCB
* 240x240 high speed IPS LCD (~60fps or so, visually is very smooth)
* Speaker with cable
* Battery cable
* Back button cable (although adding the buttons is really optional, not for everyone)

![](https://i.imgur.com/c5luPT7.jpg)

# Parts Needed to Complete the Build
The following are required in order to full complete your build:
* DC VMU shell (or a customer 3D printed shell of your making)
* Battery (see section below for recommended batteries)
* Micro USB cable
* Micro SD card
* (Optional): Tactile back buttons _(Note: the software allows you to switch the 'START/SELECT' buttons to become 'X/Y', which means it is possible to have everything mapped without adding extra buttons (because 'START/SELECT' are used a lot less frequently))_

# Batteries
Without unsoldering anything from the Pi, you can use a 450mAh comfortably, the following battery codes (search these into Aliexpress) will yield you results:
* "[403035](https://www.aliexpress.com/wholesale?SearchText=403035)" - 450mAh

If you follow the parts removal from the Pi to make it as thin as possible, the following battery codes (search these on Aliexpress) will yield you results:
* "[482953](https://www.aliexpress.com/wholesale?SearchText=482953)" - 850mAh

# The Main Board

_Top and bottom_
![](IMAGES/GEM_0.jpg)

# Electronics Guide
## 1. Basic sanity check

The first thing you should do is check that the board is safe and powers up without issue without anything connected. We can do this using ONLY the Circuit Gem PCB and a USB micro cable. DO NOT connect the Pi up yet, or battery, or LCD, or **anything** else up to it yet.

1. Plug in Micro USB (LED xx will be on)
2. Turn on power switch (LED xx will be on)
3. Plug in battery ONLY (LED xx will be on)
4. Plug in Micro USB AND battery (LED xx will be on)

## 2. OPTIONAL: Remove components from the Pi

In order to fit a bigger battery, you can remove a few components from the Pi to make it thinner. THIS IS COMPLETELY OPTIONAL. Without doing this, you can still easily fit a 450mAh battery in no problem. With the mod you can go up to 850mAh.

<details>
<summary>Click to expand</summary>

Removal is done with a heatgun, flux, and fresh solder on the connectors/pads (without adding fresh solder, it's very hard to remove).

![](IMAGES/PI_DESOLDER_1.jpg)

![](IMAGES/GEM_4.jpg)
</details>

## 3. Soldering the Pi to the board

Attaching the Pi is done by clamping it to the main board and soldering through the holes in the Pi. The idea is that the solder will melt down the holes and out the other end (where the Circuit Gem PCB is) and make contact with the PCB contacts (melting and joining to them).

Similar projects like the `Super AIO` and the `MintyPi` use the same method.

It is not the simplest of methods, and requires good solder and a correct temperature iron. You should also use flux (e.g. `tacky flux` is my favorite) and lightly pre-tin (I mean really lightly, no solder lumps/balls) the solder pads on the Circuit Gem. Each pin will need to be carefully soldered one by one and the iron held onto the solder hole for at least 10 seconds to get the solder to melt all the way down.

If you have a hot air reflow station, this can make the job a LOT easier, and is what I use every time. After soldering, apply flux to the top and slowly go over with a hot air watching for the solder to melt (it goes really shiny) and in some cases you see the solder get pulled in to the hole (successfully wicking down to the contact below).

A good example is Wermys MintyPi soldering video: https://youtu.be/ux9lXBexw0o?t=745

1. Apply kapton tape around the USB contacts to prevent shorts to GND
2. Tin the solder pads very slightly. You don't want great big balls of solder, only a tiny bit.
3. Solder the USB pads

_Prepare the solder pads_
![](IMAGES/GEM_3.jpg)

_Identify USB pads_
![](IMAGES/GEM_USB_1.jpg)

_Place Pi and solder to the USB pads_
![](IMAGES/GEM_USB_2.jpg)

4. Solder the main through holes of the Pi

_Solder through the main holes_
![](IMAGES/GEM_5.jpg)

_Completed soldering_
![](IMAGES/GEM_6.jpg)

5. Solder the speaker

## 4. Testing the Solder Connections using a Multimeter

After soldering, it would be a good idea to test out that everything is soldered correctly by matching the Pi Physical pin to the test pads and measuring for continuity with a multimeter. It should beep or read 0 ohms.

<details>
<summary>Click to expand</summary>

_Pi Zero Physical Pins_
![](IMAGES/PIZERO.png)

_Pin Mappings_

| Phys Pin on Pi | Test Pad | Description |
| --- | --- | --- |
| 1 | A | 3.3V |
| 2 | B | 5V |
| 3 | C | SDA (NC) |
| 4 | B | 5V |
| 5 | D | SCL (NC) |
| 6 |  | GND |
| 7 | F | PI_SHDN |
| 8 | E | TXD (NC) |
| 9 |  | GND |
| 10 | G | RXD (NC) |
| 11 | I | PI_PGOOD |
| 12 | H | AUD_BCLK |
| 13 | J | LCD_DC |
| 14 |  | GND |
| 15 | L | BTN_R1 |
| 16 | K | PI_VBAT_MON |
| 17 | N | 3.3V |
| 18 | M | LCD_FMARK |
| 19 | O | LCD_MOSI |
| 20 |  | GND |
| 21 | R | LCD_MISO (NC) |
| 22 | Q | LCD_RESET |
| 23 | T | LCD_SCK |
| 24 | S | LCD_CS |
| 25 |  | GND |
| 26 | U | BTN_B |
| 27 | W | BTN_L1 |
| 28 | V | BTN_DOWN |
| 29 | X | BTN_MODE |
| 30 |  | GND |
| 31 | ZA | BTN_SLEEP |
| 32 | Z | BTN_UP |
| 33 | ZC | LCD_BL_PWM |
| 34 |  | GND |
| 35 | ZB | AUD_LRCLK |
| 36 | ZD | BTN_LEFT |
| 37 | ZF | BTN_A |
| 38 | ZE | BTN_RIGHT |
| 39 |  | GND |
| 40 | Y | AUD_DOUT |
</details>

## 5. First boot
Insert pre-imaged SD, add battery/USB, power on.

## 6. Next steps
Now that the electronics are tested to be working, the only extra things you might want to do are the back buttons as these require soldering to complete. Most likely you'll want to assemble it into your case!

Case modding: https://github.com/kiteretro/Circuit-Gem/wiki/Case-Mod-Guide