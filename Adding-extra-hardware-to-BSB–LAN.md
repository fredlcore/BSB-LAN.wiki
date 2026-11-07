This section shows examples on how to add extra hardware to BSB-LAN, such as sensors or relays.
Here is an overview of the electrical connections on the BSB-LAN adapter. BSB-LAN only uses 3V3/VCC, GND, RX and TX. If you want to connect a sensor or want to use BSB-LAN on a different kind of microcontroller, you have several pin holes for these special lines that you can use.
Some ESP32-NodeMCU pins on the 3V3/GND ros are connected to the outer header row, as well as to the Olimex UEXT connector and vice versa, allowing you to connect sensors more easily.   
All non-marked pin holes are **not connected (NC)!** They are only used for stability purposes.  

<img alt="Logic Level Adapter" src="https://github.com/user-attachments/assets/eaa20c7f-8eb4-42b3-a9c5-b3484b5d3c76" />

_Connections from the 2x5 Olimex UEXT connector to the 1x15 NodeMCU row are only available from adapter revision 4.5 onwards._