_Click_ ⯈ _to expand_

## How do I force the Circuit Gem to shut down?
Turn the power switch "OFF" then press the "mode" button

## How do I install Circuit Gem Software updates?
1. Enable SSH and check that the Circuit Gem is connected to Wi-Fi then log in to the Raspberry Pi Zero using SSH
2. Run the command `cd Circuit-Gem` then run the command `sudo ./update.sh`

## How do I connect to Wi-Fi without typing out a password?
Insert your Circuit Gem SD card into a PC then create a file called `wpa_supplicant.conf` using “Notepad++” that contains the text below (insert your own country, ssid and psk)
```
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="My Network Name"
    psk="mypassword"
    key_mgmt=WPA-PSK
}
```

## How do I hide the battery icon?
1. Enable SSH and check that the Circuit Gem is connected to Wi-Fi then log in to the Raspberry Pi Zero using SSH
2. Open the file `/lib/systemd/system/cs-hud.service` by running the command `sudo nano /lib/systemd/system/cs-hud.service` then change ‘ExecStart=/home/pi/Circuit-Gem/cs-hud/cs-hud’ to ‘ExecStart=/home/pi/Circuit-Gem/cs-hud/cs-hud -s’
3. Press `CTRL` and `X` then press `ENTER` to save
4. Run the command `sudo reboot`

## How do I solder the wire to the battery?
1. Carefully remove the tape from the end of the battery and unfold the tabs so that you can see the solder points
2. Carefully unsolder the existing wires
3. Carefully solder the new wires
4. Carefully reassemble

## How do I check that the soldering was successful?
Soldering the GPIO pins pf the Raspberry Pi can be difficult. The Circuit Gem has a number of labelled test pads that can be used to verify that each pin was soldered correctly. The table below shows the relationship between test pad and Raspberry Pi GPIO pin:

<details>
<summary>Circuit Gem test pads labelled below
</summary>
<br />

_Raspberry Pi Zero Physical Pins_

![](IMAGES/PIZERO.png)

_Pin to Test Pad Mapping_

| Physical pin | Test Pad | Description |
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
<br />
</details>

## Can’t find the answer you’re looking for?
Check out the [support forum](https://www.sudomod.com/forum/viewforum.php?f=51) or e-mail kite@kitesitemshop.com