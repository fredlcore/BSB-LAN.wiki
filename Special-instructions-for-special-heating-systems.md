Some heating systems are a bit more tricky to connect BSB-LAN to because, for example, because the heating system's controller does not directly expose the CL+/CL- or MB/DB connectors. Here are more specific instructions for those heating systems:

## Connecting BAXI Luna PLatinum to BSB-LAN
## Connecting BSB-LAN to the service port

# Connecting BAXI Luna Platinum to BSB-LAN
1. Power off the heater (to be really on the safe side: unplug it from the wall outlet)
2. Carefully pull out the operating unit from the heater.  
It could be either the main operating unit:  
![Unbenannt](https://github.com/user-attachments/assets/eea5ec27-530b-4f5b-bac1-450bc5ec25c9)  
Or if you have your main operating unit placed elsewhere and it is also used as a room thermostat, then the unit to pull out will look like this one:  
![Unbenannt2](https://github.com/user-attachments/assets/2135aa13-5e8e-4a65-a573-472b5f0c10ce)  
3. Unscrew the two screws in the bottom holding the front side of the heater in place and open the heater.
4. Once opened, grab the top of the plastic housing (includes the electronics of the heater) and slowly pull it downwards (there are some clips to hold it in place, those will click out):  
![Unbenannt3](https://github.com/user-attachments/assets/fc3cce00-165a-4ad7-a158-09425f4f85b2)
5. CL-/CL+ terminals are on the M2 terminal block, so unscrew the plastic cover on the left to access the M2 terminal block:  
![Unbenannt4](https://github.com/user-attachments/assets/70538a36-3228-42f2-bf15-121515633acd)
6. CL-/CL+ terminals are the 2nd and 3rd terminals (from the top) on the M2 terminal block where the respective CL-/CL+ terminals of the BSB-LAN adapter should be connected. Please make sure not to use terminal 1 (it is constant 12V).  
![Unbenannt6](https://github.com/user-attachments/assets/5e0d7863-9450-4144-a177-d81453e22402)<img width="202" alt="Unbenannt5" src="https://github.com/user-attachments/assets/1734e568-5c7e-4e4c-a368-bf67d32835e8">  

## Connecting BSB-LAN to the service port

**Connecting BSB-LAN to the service port is not recommended!**  
While it is possible to connect BSB-LAN to the service port, we do not recommend this solution because it is much more fragile than connecting BSB-LAN to the screw terminals inside your heater. Only proceed if you have good reasons to do so and make sure that you try to connect to this port as careful and stable as possible.

![1000123126](https://github.com/user-attachments/assets/c1206f99-e979-4b1d-b80a-323ba1134df5)

Connect BSB-LAN's CL+ to the second pin from above, and CL- to the third pin from above.
