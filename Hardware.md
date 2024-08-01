Add links and info for hardware

# LORA Radio Node V1

## More Info
For more information view https://werner.rothschopf.net/202006_lora_radio_node_v1.htm

## PINOUT
![image](https://github.com/user-attachments/assets/9a7414a0-1142-48fb-a367-c5485e6372cf)

### Adafruit 32u4 
Documented in [Issue #9](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/9) \
How to connect:\
##The Things Network:
Log in with the Polytech's IoT account.\
Access the Things Stack Sandbox and under applications select _polytech-weather-station_.\
Select Register End Device:\
![image](https://github.com/user-attachments/assets/a8f16629-01bf-4873-bd50-1c61b69bdcf0)
Select the following:\
![image](https://github.com/user-attachments/assets/c4d93a47-1176-4820-ab52-c4764683227a)
Add a JoinEUI that is unique.\
After that you can test the code!

##Arduino IDE:\
Upload the Adafruit Board via this link: https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/setup

There is some startup code at https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/commit/3bc8c4a1a3944b14ba820b6ea63a7c25c0000499 \
In the arduino library ubder MCCI_LoRaWAN_LMIC_library/project_config/lmic_project_config.h comment out `#define CFG_us915` 1 and uncomment `#define CFG_au915 1` \
The library is at https://github.com/mcci-catena/arduino-lmic

In the code, the following needs updated:\
`static const u1_t PROGMEM APPEUI[8]={ 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00 };`\
`static const u1_t PROGMEM DEVEUI[8]={ 0x34, 0x96, 0x06, 0xD0, 0x7E, 0xD5, 0xB3, 0x70 };`\
``static const u1_t PROGMEM APPKEY[16] = { 0xA9, 0x2C, 0xB7, 0x16, 0x17, 0x68, 0xED, 0x2C, 0x5F, 0xE1, 0xDE, 0x49, 0x0D, 0xC0, 0xAF, 0xB9 };``
These values can be founnd on The Things Network application under the device you added.

![image](https://github.com/user-attachments/assets/3ee44c43-983a-4147-ba81-68e90ed52c6a)

Change these values to match the device you want to link it to. 

