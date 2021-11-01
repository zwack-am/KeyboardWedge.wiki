# Improved Keyboard Wedge Wiki

## Supported Hardware
* [Adafruit Trinket M0](https://www.adafruit.com/product/3500)
* [MFRC500 RFID Module](https://smile.amazon.com/dp/B07KGBJ9VG)
### Coming Soon
* [Elechouse PN532 RFID Module](https://www.elechouse.com/elechouse/index.php?main_page=product_info&cPath=90_93&products_id=2276)

## Basic Usage
The Keyboard Wedge is connected to a USB port on a computer. When a password needs to be entered an RFID chip is scanned and will output a password based on one of three mechanisms.

1. If the UID of the chip is listed in an array included in the sketch then the associated password is output. (Blue Light)
1. If the chip contains a string of the format ZPKWxxxxxxxxx\0, where \0 is the null character, the password (xxxxxxxxx) is output. (Green Light)
1. If no other case occurs then the UID in hexadecimal is output. (Red Light)

All output occurs as a USB keyboard device. The "dotstar" multi colour LED on the Trinket M0 will be White, and change to one of the above colours depending on which mode is used for a given chip.

## Construction

The following pins need to be connected between the Trinket MO and the MFRC522 for this to work.
```
    TRINKET PIN      MFRC522 PIN
         0                SDA
         1                RST
         2               MISO
         3                SCK
         4               MOSI
         3V              3.3V
        Gnd               GND
```

## Support

Either open an issue (for bugs OR feature requests) against this repository, or visit [The Dangerous Things Forum](https://forum.dangerousthings.com/t/improved-keyboard-wedge/12642)

## Cases
At least one person on the Dangerous Things Forum has been working on a 3D printable case design.  Links will be added as I am made aware of them.

