In addition to the sensor data that your heating system provides (such as outside, room or flow temperature), you can also add your own sensors for additional data collection. There are three types of sensors that are supported by BSB-LAN "out of the box":

- DS18B20 temperature sensors (a.k.a. "OneWire", "1-Wire" or "Dallas" temperature sensors)
- DHT22 temperature/humidity sensors
- BME280 temperature/humidity/pressure sensors

## DS18B20 temperature sensors

In order to connect a DS18B20 sensor to the microcontroller, you have to identify an unused data pin first (for the Olimex EVB, you can repurpose one of the two I2C GPIO pins 13 and 16, located on the UEXT connector on pins 5 and 6). For other microcontrollers, please check the respective pinout. The identified pin on the microcontroller is referred to as `GPIO-DATA` from now on.  
On the sensor side, the pins are either referred to as `VCC`, `DATA` and `GND`, or the cables are color-coded, where black usually refers to `GND`, red to `VCC` and the remaining connection to `DATA`. In any case, make sure to check the documentation.  
Then you have to make the following connections:
|DS18B20|Microcontroller|
|-------|---------------|
|VCC    |5V or 3V3      |
|DATA   |GPIO-DATA      |
|GND    |GND            |