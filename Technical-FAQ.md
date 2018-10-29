## What Pi should I use with the Circuit Gem?

You can use a Raspberry Pi Zero or Raspberry Pi Zero W with the Circuit Gem. The Raspberry Pi Zero WH will work but is not recommended, as it requires the careful removal of the pre-soldered GPIO header first.

## What size is the screen on the Circuit Gem?

The screen is a 240x240 pixel, 1.54" diagonal TFT display driven by SPI

## How is button input managed on the Circuit Gem?

The buttons are mapped to GPIO inputs on the Pi. _(exact layout forthcoming)_

## How can I test my inputs once the Pi is soldered to the Circuit Gem?

A series of marked test points, labeled A-Z (plus 2X and 2Y) are on the front of the PCB. 

![](IMAGES/GEM_0.jpg)

Using these test points, you can test connectivity to the Pi for each button input per the table below:
_(insert table of input mappings here)_

## How do I fit a larger battery inside the Circuit Gem?

Remember: THIS IS COMPLETELY OPTIONAL. Without doing this, you can still easily fit a 450mAh battery in no problem. But with the mod, you can go up to 850mAh. You will need to replace several components and remove several others from the Pi Zero W to make it thinner. _(list of exact components and locations coming soon)_

<details>
<summary>Click to expand and see modification details</summary>

Removal is done with a heatgun, flux, and fresh solder on the connectors/pads (without adding fresh solder, it's very hard to remove).

![](IMAGES/PI_DESOLDER_1.jpg)

![](IMAGES/GEM_4.jpg)
</details>

## Will it blend?

...that is the question. It is expected that the Circuit Gem **will** blend using a BlendTec blender. Please use appropriate safety gloves, goggles, and do not breathe the dust of the blended PCB/Pi/VMU.  WARNING: Putting any part of your Circuit Gem in any brand of blender will void your warranty.
