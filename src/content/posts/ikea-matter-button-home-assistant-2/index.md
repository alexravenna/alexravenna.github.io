---
title: 'Adding an IKEA Matter button to Home Assistant (Part 2)'
series: 'First Matter Device'
published: 2026-12-08
description: 'How I finally added my first Matter device to Home Assistant.'
tags: ['ikea', 'smart-home', 'home-assistant', 'matter', 'zigbee', 'amazon']
---

In [part 1](../ikea-matter-button-home-assistant/index.md) I described my failed attempt to add my first Matter device (an IKEA BILRESA button) to my Home Assistant instance.

[SONOFF Zigbee/Thread PoE Dongle Max](https://www.amazon.de/-/en/dp/B0FMJH4DPN)

## Installation

Once the Dongle Max arrived I first looked into whether or not I could save a power outlet and power the dongle through PoE (Power over Internet). After finding the specs of my router, I learned that it doesn't support PoE. Oh well.

:::note
If your router supports PoE it should so that somewhere, maybe with a reference to which PoE standard it implements:

- IEEE 802.3af (up to 15.4 W)
- IEEE 802.3at (up to 30 W)
- IEEE 802.3bt (up to 60 W or 90 W)

The router should support XXX for this dongle to work.
:::


Once it was plugged in to power and ethernet, I was able to navigate to the admin site at [dongle-m.local](http://dongle-m.local/#/login):
![alt text](image.png)

After setting a password I was logged in and greeted with the admin dashboard, with a large selection of information and settings:
![alt text](image-1.png)
![alt text](image-2.png)

The first thing I did was allow the dongle to download and flash the latest firmware version (V2.0.0 at the time of writing)
## Resources

![alt text](image-3.png)