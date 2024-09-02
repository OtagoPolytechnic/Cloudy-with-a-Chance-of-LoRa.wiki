We were tasked with assisting Martin's CO2 project with new sensors, including testing/verifying existing ones and ensuring any new ones are giving correct readings.

Martin has requested as many CO2 sensors as we can provide. 

### Existing hardware
We tested the Adafruit Feather 32u4's and found that they can only handle one sensor per board. This means they are ideal for the CO2 sensors. 

### Results
The feathers only support the use of tiny lora which means we can only use abp on them we have figured out how to get this working.
We know have data uploading to the ttn using this format.
We have also decided against buying more feathers and swapping to ttgos they are slightly cheaper and more grunty so future sensors that are made once all feathers are used up will use ttgos