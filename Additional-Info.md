There is a fuse built into the software to protect the USB port if you connect too many or wrong LEDs.

`FastLED.setMaxPowerInVoltsAndMilliamps(5, 500);  // should prevent the 5V Led Strip from drawing more than 500mA current to protect the USB port.`

This limits the current to 500mA.

This function is experimental because I have not tested it!

I assume no liability for damage if this function fails!

---

Generally it is not recommended to connect more than 6 Led's.

With 6 LEDs running at 100% brightness you usually don't get into the USB power limit and the ESP32 can handle that too.

I tested it once and it was maxed out at 250mA.

In theory, you can control a lot more LEDs with an external 5V voltage and ground.

But please also note that you have to expand the electronics and insert a capacitor to compensate for voltage peaks.
