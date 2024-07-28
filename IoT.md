# What have we learnt?

Internet of Things is when a large number of devices are connected to the Internet. These devices communicate with people and other devices or things, providing sensor data to storage solutions where the data can then be processed and analysed to learn more. 

![image](https://github.com/user-attachments/assets/31a50a9e-b79d-4780-b824-7942e8ee125e)\
_https://thingspeak.com/pages/learn_more_

# The LoRA Network (LoRaWAN).
LoRaWAN is a wireless communication protocol designed for long-range communication with low-power devices and applications that can transmit small chunks of data with low bit rates, making it ideal for our weather station.

## Using the LoRaWAN for our Weather Station.
Our weather station will be equipped with various sensors (_tbc_) and it can transmit data wirelessly via LoRaWAN:
* Sensor Integration: Each sensor node collects weather data and sends it to nearby LoRaWAN gateways.
* Network Infrastructure: Gateways forward data to a central server, which manages communication and ensures data reliability.
* Advantages: LoRaWAN's long range and low power consumption are beneficial for deploying weather stations across wide geographical areas, with sensors lasting for years on battery power.

## The Things Network
https://www.thethingsnetwork.org/

_A global collaborative Internet of Things ecosystem that creates networks, devices and solutions using LoRaWAN®._\
The Things Network uses LoRaWAN to connect and communicate small packets of data such as sensor data, making it the best use-case for our weather station. 

### Other sensors, modules and trackers. 
Other trackers found are ones such as the SparkFun Artemis Global Tracker (RRP: $399USD) which is a module that includes a modem, receiver and sensor. It is Arduino-compatible and you can easily attach sensors to it. It comes with on-board sensors such as MS8607 pressure, humidity and temperature which work down to -40C and 10mbar. 

### Resources and references

Thingspeak is a platform that provides data anal
https://thingspeak.com/

_What are LoRa and LoRaWAN?_ https://www.thethingsnetwork.org/docs/lorawan/what-is-lorawan/ 

