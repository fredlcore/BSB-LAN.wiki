This is a list of links to projects that have been developed around BSB-LAN and complement its use. Please take note that in case of questions etc., you have to get in touch with the maintainers/authors of these projects directly. Also, some of these projects may be based on older versions of BSB-LAN and thus not necessarily work with current versions of BSB-LAN, in case they haven't been maintained for some time.

- BSB-LAN contributor @dukess has created a [BSB-LAN fork](https://github.com/dukess/BSB-LAN/tree/BLE-sensors) that supports Bluetooth Low Energy (BLE) sensors such as the Xiamo Mijia sensors. A complete list of supported sensors can be found [here](https://github.com/pvvx/ble_monitor).

- BSB-LAN contributor @DE-cr has created [BSBmonCR](https://github.com/DE-cr/BSBmonCR), a software that runs on an ESP32 which connects to BSB-LAN and then monitors selected values and displays them as graphs on an optional external display.  
![BSBmonCR](https://github.com/fredlcore/BSB-LAN/assets/24660955/1d41f604-28cc-43e9-b290-b7d805ddfcb1)  
He has also written [several Python scripts](https://github.com/DE-cr/BSB-LAN/tree/BSB-LAN_evaluate_datalogs/BSB_LAN/scripts/BSB-LAN_evaluate_datalogs) that take BSB-LAN's log output to create pivoted CSV files that can be used for more insightful diagrams.

- GitHub user @DaddySun has come up with a [solution for ESPeasy](https://github.com/DaddySun/Smart_Home_DIY/blob/master/Raumf%C3%BChler%20mit%20OLED) on how to use an ESP8266-based Wemos D1 with an attached DHT22 temperature sensor to periodically send the room temperature to the heater via BSB-LAN. You can find the schematics for the project [here](https://github.com/DaddySun/Smart_Home_DIY/blob/master/Raumf%C3%BChler%20mit%20OLED.PNG).

- An interesting, but unfortunately currently outdated solution to emulate a room unit that sends the room temperature to the heater and also displays several parameters has been developed by FHEM user Andreas29. If someone wants to implement this using the custom code structure of BSB-LAN, please let us know! Information about this approach can be found [here](https://forum.fhem.de/index.php/topic,91867.0.html) and [here](https://forum.fhem.de/index.php/topic,29762.msg878214.html#msg878214) (unfortunately in German only).

