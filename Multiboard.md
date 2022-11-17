# Usage
Buttons:
* S1: BOOT button
* S2: EN button

DIP switch:
* top switch is for turning ESP module on/off.
* Bottom switch is for turning NRF module on/off.

# Assembly

Assembly is pretty straight forward. 
* When placing the LED make sure to face ground towards the resistor to its left.
* Take extra care aligning the ESP32, dont want any shorts.
* Don't put too much solder on the pins of the sdcard holder, otherwise you might have issues inserting the sdcard later.
* orientation on all other components doesnt matter
<br />
## Components

- C1: 0.1 uF
- C3: 0.1 uF
- C6: 0.1 uF
- C7: 0.1 uF
- C5: 1 uF
- C2: 10 uF
- C4: 10 uF

- R1: 68 Ohm
- R2: 1K Ohm

- SD CARD: 503182-1852
- S1 & S2: momentary push button switch (RKC2SJF170SMTR LFS)

- DIP: standard 2.54 pitch 2 pole dip switch

#### All resistors and capacitors are SMD 1206 sized

<br />


# Programming

Programming can be done through a standard serial TTL to USB programmer or through the flipper's uart-to-usb app, but I haven't always had the best results when using the flipper for some unknown reason. So I recommend using a USB programmer. Make sure to program it using 3.3V!

You can connect the programmer to the pins of the multiboard like this:

| programmer  | multiboard  |
| ---  | ---  |
| GND  | GND  |
| VCC  | VCC  |
| TX  | pin 13  |
| RX  | pin 14  |



### Putting the ESP32 into programing mode:
make sure the ESP is getting power using the DIP switch 

1. Hold down the BOOT button 
2. Press the EN button once
3. Wait a second or two and release the BOOT button

<br />

## Flashing marauder

### Method 1 (OTA):

1. Download the Arduino IDE [here](https://www.arduino.cc/en/software)
2. Go to `file > preferences` and in the `Additional Boards Manager URLs` paste this link: 
   - https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
3. Go to `Tools > Board > Boards manager`, search for "esp" and install the esp32 library by Espressif Systems.
4. Go to `Tools > Board > ESP32 Arduino` and select `ESP32S2 Dev Module` and fill in these settings:
   ``` 
   Upload Speed:"115200"
   Port:"port of your board"
   Partition Scheme: "Minimal SPIFFS (Large APPS with OTA)"
   Flash Size: "4MB"
   ```
   leave the rest unchanged

5. Copy [this](https://raw.githubusercontent.com/justcallmekoko/ESP32Marauder/master/MarauderOTA/MarauderOTA.ino) code into the window.
6. Compile and upload your code
7. Reset the board and wait for the AP to boot up
8. Connect to a Wi-Fi network called `MarauderOTA` with the password `justcallmekoko`
9. Navigate to http://192.168.4.1/
10. Login using these credentials:
    - Username: `admin`
    - Password: `admin`
11. One the page loads refresh the page once
12. Upload the [latest release](https://github.com/justcallmekoko/ESP32Marauder/releases/latest) ending in `flipper.bin`, click `update` and wait for it to finish
13. Reboot the board one more time, and its ready for use

### Method 2 (Flasher):