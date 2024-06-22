The ESP32-NodeMCU microcontrollers do not come with a card reader, however there exist small and inexpensive external card readers that can be connected to the ESP32. There are several types of card readers available and generally two ways on how to connect them. One is via SPI and one is via SD_MMC. While SD_MMC is about twice as fast as SPI, SPI is nevertheless recommended because it does not cause problems when pressing the `RESET`/`BOOT` key.  
Some cards or readers support both ways, some just one, so you must either have a close look at the specs or simlpy try it out.

## SPI mode
On card readers that have pins labeled `MOSI`, `MISO` or `CS`, you can safely assume that this reader supports SPI:
![310550886-3ba473da-ff15-4d72-84b9-a64d78c09af2](https://github.com/fredlcore/BSB-LAN/assets/24660955/576e5b56-a339-48d3-a939-250dd8d1879a)
Standard-sized SD card reader connected via SPI.
![309470660-d3ff9f3c-56b4-4d16-94fe-65fe1c2e784c](https://github.com/fredlcore/BSB-LAN/assets/24660955/805b81cf-f77e-4874-b2a8-edfba917ce20)
The connection to the microcontroller need to be done this way:  
SPI SD Card Adapter | Joy-It ESP32 NodeMCU
-- | --
VCC | VIN*
CS |GPIO5
MOSI | GPIO23
CLK | GPIO18
MISO | GPIO19
GND | GND


SD Card Adapter | ESP32 MCU
-- | --
3.3V | 3.3V
CS* |
MOSI | GPIO15
CLK | GPIO14
MISO | GPIO2
GND | GND

*: Disconnected