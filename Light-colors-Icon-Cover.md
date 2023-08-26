Here you can see an overview of how the leds are controlled.

## V2.1

### Wifi Icon

Orange - connecting to Wifi
Yellow - connecting to MQTT
Green - connection is working and connected

### HMS

White - No HMS Errors
Red - HMS Error detected (you can see the details on the http://deviceip/info page)

### Calibration

White - no calibration
Blue - some calibration is going on


**The icons on the left are always controlled in cases and therefore I explain them differently here than the others.**

### Printer IDLE

All White

### Printing

All Green

### Calibration for Bed

Bed Blue

### Calibration Printhead

Printhead Blue

### Heating up Bed

Bed Orange

### Printer Pause

All Yellow

### Finish Print

Rainbow Effect (remains until a new print starts or the printer is switched off and on again)

### unknown gcode state

Purple (means that there are not implemented things on the mqtt for this value or wrong value is send)
