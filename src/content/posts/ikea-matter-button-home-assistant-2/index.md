---
title: 'Adding an IKEA Matter button to Home Assistant (Part 2)'
series: 'First Matter Device'
published: 2026-12-08
description: 'How I finally added my first Matter device to Home Assistant.'
tags: ['ikea', 'smart-home', 'home-assistant', 'matter', 'zigbee', 'amazon']
---

In [part 1](../ikea-matter-button-home-assistant/index.md) I described my failed attempt to add my first Matter device (an IKEA BILRESA button) to my Home Assistant instance.

[SONOFF Zigbee/Thread PoE Dongle Max](https://www.amazon.de/-/en/dp/B0FMJH4DPN)

## Dongle Installation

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

## Connecting to Home Assistant

First, I had to add the OpenThread Border Router (OBTR) app to Home Assistant. This can be found under "Settings -> Apps -> Install app -> search for "openthread":

![alt text](image-4.png)

Click on the app entry, then on "Install".

After the app is installed, you should see it in the "Apps" view:
![alt text](image-6.png)

The app assumes that the connection to the Thread Border Router will be via a hardware connection (e.g. USB), but a connection through the network (TCP/IP) is also possible, even if not recommended.

In order to enable this configuration possibility, you have to toggle "Show unused optional configuration options":

![alt text](image-7.png)

I entered:

Device: select any (it doesn't matter)
Baudrate: 115200 (taken from the Dongle overview page)
Hardware flow control: false (disabled)
Network device: 192.168.2.110:6638 (the IP address of the Dongle)

and left everything else as it was.

You may have noticed a screenshot above that the app is shown as "stopped". 
![alt text](image-5.png)

After starting it:

![alt text](image-8.png)

And at long last, I have another Thread Border Router available under Settings -> Connectivity - Thread:

![alt text](image-9.png)

## Resources

[SONOFF Dongle documentation for HA-OTBR](https://dongle.sonoff.tech/guide/dongle-m/connecting-to-home-assistant-via-otbr-app-mp10/)

[Home Assistant documentation for the Thread integration](https://www.home-assistant.io/integrations/thread/#adding-a-third-party-thread-adapter-to-home-assistant)

![alt text](image-3.png)