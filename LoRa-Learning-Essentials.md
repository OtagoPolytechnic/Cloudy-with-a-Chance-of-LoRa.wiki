Author : Taylah Baillie

## Useful Resources to get started 

https://au1.cloud.thethings.network/console/applications/polytech-weather-station
https://www.thethingsindustries.com/docs/hardware/devices/models/lilygo-lora32/ 

# LoRa 

The lily-go esp32 is what we use to send data from the sensor in the weather station to the TTN account in order to get the information and send it to the website

## TTN
its recommended to make a personal TTN account to learn how to set up your device and send data
on here you can see the data being received from your set up tech, as well as general info about your tech.

# How to Get started! 
this is a step by step on how to set up basic functionality for your Lora module

1. make a TTN account based off of how to set it up in the above documentation (The things industries)

2. Get yourself a Lora Module, and in the IDE download the libraries RadioLib, and MHZ19 (caps)

3. Open up File, find Preferences, click on Additional Boards Manager URLS, and add "https://espressif.github.io/arduino-esp32/package_esp32_index.json"

4. use the code in the branch "lilygo-learning" and use the code in there

5. in that code, change the joinEUI, DevEUI, appkey, NwkKey as needed.

## The code
the code I've provided is a bit scary to look at, and not all of it is needed, but its good to know about nevertheless, shown below is the part of the code that is being sent (its just to random numbers), and then the payload formatter, that expects two random numbers.
![image](https://github.com/user-attachments/assets/f034b408-0768-4850-a192-dae5d449a0ea)
 
![image](https://github.com/user-attachments/assets/599085a8-2386-4307-93ef-af84b33ec89f)

so in order to do anything else, besides sending two random numbers youd need to change those with whatever your sensor is returning.

