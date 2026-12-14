# Attaky Radio series
The firmware runs on the Attaky Core (ESP32-S3) with the Attaky FM/AM radio module. The Attaky has no rotary encoder and no GPIO buttons: the keys and the capacitive touch screen are read over I2C, the backlight is dimmed with PWM and the battery level comes from the fuel gauge of the power module. Everything else works as on the other models, including XDR-GTK and RDS Spy over the USB port.

This page is based on the port by [Attaky](https://github.com/Attaky-Module/TEF6686_ESP32).

## Keys
| Key | Function |
|---|---|
| LEFT / RIGHT | Tune down / up on the main screen, previous / next in menus and lists |
| UP / DOWN | Volume up / down (-20 to +20 dB, shown in a popup over the modulation meter) |
| SELECT | Rotary push: step size, navigate, long press toggles iMS and EQ |
| L1 | MODE: short press auto / manual or leave the menu, long press opens the menu |
| R1 | BAND: short press switches the band, long press opens the advanced RDS screen |
| L1 + R1 held | Key lock |
| Ninth key | BW: short press forced mono / stereo, long press bandwidth |
| POWER | Short press switches the screen off and on. A long press cuts the power in hardware |

The key combinations at power-up work as on the other models, with SELECT as the rotary button. BW + SELECT held while switching on restores the default settings.

## Compiling with PlatformIO (recommended)
The repository contains a ready PlatformIO environment called `attaky` with all board and display settings.
1. Install [PlatformIO](https://platformio.org/install) (the VS Code extension or the command line tool).
2. Download the source code as described on [Installing the software](Installing-the-software).
3. Open a terminal in the TEF6686_ESP32 folder and build:
```
pio run -e attaky
```
The first build downloads the ESP32 platform and the libraries, which takes a few minutes.

## Compiling with the Arduino IDE
The Arduino IDE can build the firmware as well, but the settings that PlatformIO takes from `platformio.ini` must be set by hand.
1. Install the ESP32 board package **version 3.x** as described on [Installing the software](Installing-the-software).
2. Open `src/config.h` and remove the `//` in front of `#define ATTAKY`.
3. Copy `partitions_attaky.csv` over `partitions.csv` in the sketch folder (the Arduino IDE reads the custom partition table from that name).
4. Create a file `build_opt.h` in the sketch folder with this single line. The menus of the firmware need a larger loop stack than the default:
```
-DARDUINO_LOOP_STACK_SIZE=32768
```
5. Replace the content of `User_Setup.h` of the TFT_eSPI library (Documents/Arduino/libraries/TFT_eSPI) with:
```
#define ST7789_DRIVER
#define TFT_SDA_READ
#define TFT_RGB_ORDER 0
#define TFT_WIDTH  240
#define TFT_HEIGHT 320
#define TFT_MOSI 13
#define TFT_SCLK 11
#define TFT_CS   45
#define TFT_DC   12
#define TFT_RST  10
#define TFT_BL   14
#define USE_HSPI_PORT
#define SMOOTH_FONT
#define SPI_FREQUENCY       27000000
#define SPI_READ_FREQUENCY  20000000
#define DISABLE_ALL_LIBRARY_WARNINGS
```
6. Select Tools > Board > ESP32 Arduino > **ESP32S3 Dev Module** and set:
   - USB Mode: **Hardware CDC and JTAG**
   - USB CDC On Boot: **Disabled**
   - Flash Mode: **DIO 80MHz**
   - Flash Size: **16MB (128Mb)**
   - PSRAM: **Disabled**
   - Partition Scheme: **Custom**
   - Upload Speed: 921600
7. Click Verify. The sketch compiles with a few warnings from the libraries and ends with "Done compiling".

## Uploading
The USB port of the Attaky is a CH340 serial converter. No BOOT button is needed: the uploader resets the board itself.
1. Connect the radio to the computer with a USB cable and switch it on. The Device Manager shows it under Ports as USB-SERIAL CH340 (COMx).
2. Upload with PlatformIO (replace COM7 with your port):
```
pio run -e attaky -t upload --upload-port COM7
```
   or click Upload in the Arduino IDE after selecting the port under Tools > Port.
3. The upload ends with "Hard resetting via RTS pin". The radio restarts once more by itself after the first start to detect the tuner patch; that is normal.

Coming from the original Attaky firmware, the first start takes the default settings of this firmware. Erasing the flash is not needed; if you want a clean start anyway, run `pio run -e attaky -t erase --upload-port COM7` before the upload.

## Tips
- The dynamic SPI speed of the menu works on the Attaky; the default of 27 MHz is the speed the panel was tested with.
- The firmware does not print anything on the USB serial port, so the port stays free for XDR-GTK and RDS Spy.
- The squelch is off by default, because the Attaky has no squelch potentiometer; the level in the menu is used when it is switched on.
