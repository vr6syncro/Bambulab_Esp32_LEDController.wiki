How do I connect the LED Strip?

The LED Strip Data wire is connected to the ESP32 `Pin16 (GPIO16, RX on many Dev Boards)`.
This pin is also often referred to as `DIN` on the LED strip.

If you have single leds, connect the second and consecutively from DOU(T) to DIN.

Example:
Controller Pin - DIN LED DOU - DIN LED DOU....

5V is connected to 5V

Ground goes to GND

The best way to find the right assignment for your board is to google your `board name` as an image search and write a `pinout` behind it as a search term.