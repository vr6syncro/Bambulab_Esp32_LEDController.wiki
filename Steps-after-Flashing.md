Connect your smartphone to the controller.

Search for the access point: `Bambulab_Esp32_LEDController`.

The WiFi AP password is: `password`.

Connect the controller to your WiFi. Make sure there is sufficient signal strength.

While connected to the device navigate to `192.168.4.1`

Enter your SSID and your password.

(Optional but recommended)

Now enter your MQTT access data a little further down.

The username is always: `bblp`.
Port is always: `8883`.

IP is the IP address of your printer
Serial is the serial number of your printer, please enter in capital letters.

The access code is the printer access code

IP, serial number and access code can be found in the printer screen.

Now save and let the controller restart.

Now it should connect to the WiFi and the MQTT.

After starting, there are always a few logs on the console.
It should look like this:
![](https://github.com/vr6syncro/Bambulab_Esp32_LEDController/blob/main/wiki/ConsoleOutput.png)
