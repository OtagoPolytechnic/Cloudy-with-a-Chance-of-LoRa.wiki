Add links and info for hardware


# LORA Radio Node V1

## More Info
For more information view https://werner.rothschopf.net/202006_lora_radio_node_v1.htm

## PINOUT

![image](https://github.com/user-attachments/assets/9a7414a0-1142-48fb-a367-c5485e6372cf)


### Adafruit 32u4 
Documented in [Issue #9](https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/issues/9) \
How to connect:\
Upload the Adafruit Board via this link: https://learn.adafruit.com/adafruit-feather-32u4-bluefruit-le/setup \

There is some startup code at https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa/commit/3bc8c4a1a3944b14ba820b6ea63a7c25c0000499 \
In the arduino library ubder MCCI_LoRaWAN_LMIC_library/project_config/lmic_project_config.h comment out `#define CFG_us915` 1 and uncomment `#define CFG_au915 1` \
The library is at https://github.com/mcci-catena/arduino-lmic \
