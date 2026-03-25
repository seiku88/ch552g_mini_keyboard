# USB Mini Keyboard with CH552G (For 6 keys + 1 knob layout)
Huge thanks to eccherda for working on the [original repo](https://github.com/eccherda/ch552g_mini_keyboard)!

## About this fork
- Changed the code to support 6 keys + 1 knob layout

---

## Introduction
This project began with the purchase of a compact USB keyboard with three keys from AliExpress, seemingly without any specific purpose in mind. The original software required for this keyboard was provided as a .exe file, which I downloaded from a Google Drive repository. However, since I don't have access to a Windows PC to test it, I'm quite certain that most antivirus software would not approve of it.

I decided to open it and try to program it myself.

![Keyboard](img/keyboard.jpeg)

![Menu](img/key_menu.gif?raw=true)

Change keyboard config rotating the encoder while is pressed


## What's Inside

The core of the board features a wch-ic CH552G microcontroller, three buttons, a rotary encoder, and three addressable LEDs.

![Bottom](img/bottom.jpeg?raw=true)

## CH552G microcontroller

![CH552G](img/ch552g.png?raw=true)


## How to Build

This firmware uses the Arduino platform to simplify the build process. I built it on a MacBook Pro with an M1 chip.

1. Install the Arduino IDE.
2. Add support for CH552G:
   - Go to Preferences -> Additional Board Manager.
   - Add https://raw.githubusercontent.com/DeqingSun/ch55xduino/ch55xduino/package_ch55xduino_mcs51_index.json.
3. Open the project `ch552g_mini_keyboard.ino`.
   - In the Tools menu, select CH55xDuino board.
   - In Tools, select bootloader: P3.6 (D+) Pull up.
   - In Tools, select clock source: 16MHz (internal) 3.5V or 5V.
   - In Tools, select upload method: USB.
   - In Tools, select USB Setting: USER CODE w/148B USB RAM.
4. Compile the project.

### How to flash firmware
Warning: *Original firmware will be completely lost!*

#### MacOS
5. Set the keyboard in bootloader mode (see below).
6. Flash the project in the Arduino IDE.

#### Windows
5. Install CH372DRV driver and WCHISPTool from the official WCH site: [https://www.wch-ic.com/downloads/CH372DRV_EXE.html] [https://www.wch-ic.com/downloads/WCHISPTool_Setup_exe.html]
6. Open WCHISPTool and select Chip series 55x, then model 552.
7. Select the compiled `.ino.hex` file on the Object File1 row.
8. Set the keyboard in bootloader mode (see below).
9. Click the Download button.


## Setting up the Keyboard in Bootloader Mode

To enter bootloader mode, CH552G require connect pin P3.6 to vcc with a 10K pull-up resistor. To do this:
- Short the R12 on the bottom of the board and connect the board to your PC.
- If it doesn't work, connect pin 3 to GND while also connecting pin P3.6 to vcc.
  ![Short](img/short.jpeg?raw=true)
- You can now proceed to flash the firmware.
- Once the firmware is successfully flashed, to *return to bootloader mode, reconnect the USB interface while either pressing the encoder button or in running mode simultaneously press all the buttons*.

```C
  // Go in bootloader more if connected with encoder button pressed
  if (!digitalRead(PIN_BTN_ENC))
  {
    NEO_writeHue(0, NEO_CYAN, NEO_BRIGHT_KEYS); // set led1 to cyan
    NEO_writeHue(1, NEO_BLUE, NEO_BRIGHT_KEYS); // set led2 to blue
    NEO_writeHue(2, NEO_MAG, NEO_BRIGHT_KEYS); //  set led3 to magenta
    NEO_writeHue(3, NEO_RED, NEO_BRIGHT_KEYS); // set led4 to red
    NEO_writeHue(4, NEO_YEL, NEO_BRIGHT_KEYS); // set led5 to yellow
    NEO_writeHue(5, NEO_GREEN, NEO_BRIGHT_KEYS); //  set led6 to green
    NEO_update();                              // update pixels
    BOOT_now();     // jump to bootloader
  }
```



# Firmware feature

This firmware as can setup keyboard in different configuration.
Edit configuration.cpp to change it
To change configuration keep press rotary encoder and change configuration.

On configurtion is possible to send keyboard or mous event and setup automatic cycle rutine

![Menu](img/key_menu.gif?raw=true)

## Current configuration
### Configuration 1
| Keys | | | Encoder |
| - | - | - | - |
| (U1) `ctrl+z` | (U2) `ctrl+y` | (U3) `ctrl+a` | (CW) `alt+tab` |
| (U4) `ctrl+v` | (U5) `ctrl+c` | (U6) `ctrl+x` | (CCW) `alt+shift+tab` |

### Configuration 2
| Keys | | | Encoder |
| - | - | - | - |
| (U1) `ctrl+z` | (U2) `ctrl+y` | (U3) `ctrl+shift+b` | (CW) `scroll down` |
| (U4) `p` | (U5) `page down` | (U6) `page up` | (CCW) `scroll up` |

### Configuration 3
| Keys | | | Encoder |
| - | - | - | - |
| (U1) `ctrl+z` | (U2) `ctrl+y` | (U3) `alt->e->x` | (CW) `ctrl+tab` |
| (U4) `v` | (U5) `j` | (U6) `p` | (CCW) `ctrl+shift+tab` |


## Pinout
- BUTTON U1: P1.1
- BUTTON U2: P1.7
- BUTTON U3: P1.6
- BUTTON U4: P1.5
- BUTTON U5: P1.4
- BUTTON U6: P3.2
- BUTTON R: V33
- ENCODER A: P3.1
- ENCODER B: P3.0
- LED: P3.4

## Additional resources

Here are the resources I used for reprogramming the firmware:

- [How to Program a Really Cheap Microcontroller](https://hackaday.com/2019/02/17/how-to-program-a-really-cheap-microcontroller/#more-345535)
- [RGB Macropad Custom Firmware](https://hackaday.io/project/189914-rgb-macropad-custom-firmware)
- [CH552G Macropad Plus](https://oshwlab.com/wagiminator/ch552g-macropad-plus)
- [ch554_sdcc on GitHub](https://github.com/Blinkinlabs/ch554_sdcc)
- [ch55xduino on GitHub](https://github.com/DeqingSun/ch55xduino)
- [CH552G Product Page](https://www.esclabs.in/product/ch552g-8-bit-usb-device-microcontroller/)
- [LCSC Product Page](https://www.lcsc.com/product-detail/Microcontroller-Units-MCUs-MPUs-SOCs_WCH-Jiangsu-Qin-Heng-CH552G_C111292.html?utm_source=digipart&utm_medium=cpc&utm_campaign=CH552G)
- [CH552G Datasheet](http://www.wch-ic.com/downloads/file/309.html)


# License
![license.png](https://i.creativecommons.org/l/by-sa/3.0/88x31.png)

This work is licensed under Creative Commons Attribution-ShareAlike 3.0 Unported License. 
(http://creativecommons.org/licenses/by-sa/3.0/)