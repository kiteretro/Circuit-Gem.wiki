# Technical FAQ

## What size is the screen on the Circuit Gem?

The screen is a 240x240 pixel, 1.54" diagonal TFT display driven by SPI

## How is button input managed on the Circuit Gem?

The buttons are mapped to GPIO inputs on the Pi. _(exact layout forthcoming)_

## How do I fit a larger battery inside the Circuit Gem?

Remember: THIS IS COMPLETELY OPTIONAL. Without doing this, you can still easily fit a 450mAh battery in no problem. But with the mod, you can go up to 850mAh. You will need to replace several components and remove several others from the Pi Zero W to make it thinner. _(list of exact components and locations coming soon)_

<details>
<summary>Click to expand and see modification details</summary>

Removal is done with a heatgun, flux, and fresh solder on the connectors/pads (without adding fresh solder, it's very hard to remove).

![](IMAGES/PI_DESOLDER_1.jpg)

![](IMAGES/GEM_4.jpg)
</details>