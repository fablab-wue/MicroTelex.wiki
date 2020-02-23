# ESP Pins

![](img/IMG_0051.jpg)

### ESP8266 Pinout on Board 'Wemos D1 mini (pro)':

[ESP8266 Pinouts](https://randomnerdtutorials.com/esp8266-pinout-reference-gpios/)

| Function | Name | GPIO | Comment |
| --- | --- | --- | --- |
| TXD | D1 | 5
| RXD | D3 | 0 | internal pullup, boot
| RLY | D2 | 4 | high active
| LED | D4 | 2 | low active, board LED to Vcc
| ONS | D0 | 16 | NO internal pullup, optional
| Free | D5...D8, A0 | 14, 12, 13, 15, ADC0

> Note: D8 has internal pulldown, D0 has no internal pullup/down

### ESP32 Pinout on Board 'NodeMCU-32S':

[ESP32 Pinouts](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/)

| Function | GPIO | Comment |
| --- | --- | --- |
| TXD | 4
| RXD | 0 | internal pullup, boot, board Button
| RLY | 12 | high active
| LED | 2 | high active, board LED to GND
| Free | 5, 13...19, 21...27, 32...33, (34, 35, 36, 39 readonly)
| NotUse | 1, 3, 6...11

### ESP32 Pinout on Board 'ESP32 Pico':

![](https://dl.espressif.com/dl/schematics/pictures/esp32-pico-kit-v4.jpeg)
*Source: espressif.com*

[ESP32 Pico Documentation]( http://esp-idf.readthedocs.io/en/latest/get-started/get-started-pico-kit.html#get-started-pico-kit-v4-board-front)

### ESP32wrover Pinout on Board 'TTGO-Koala V1.0':

[ESP32wrover Pinout](http://ae01.alicdn.com/kf/HTB19uOebtfvK1RjSspoq6zfNpXaG.jpg_q50.jpg)

| Function | GPIO | Comment |
| --- | --- | --- |
| LED | 5 | high active, board LED (green) to GND
| NotUse | 16, 17
