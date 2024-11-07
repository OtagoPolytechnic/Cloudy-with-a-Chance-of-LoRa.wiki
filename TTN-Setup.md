Log in with the Polytech's IoT account.\
Access the Things Stack Sandbox and under applications select _polytech-weather-station_.\
Select Register End Device:\
![image](https://github.com/user-attachments/assets/a8f16629-01bf-4873-bd50-1c61b69bdcf0)
Select the following:\
![image](https://github.com/user-attachments/assets/c4d93a47-1176-4820-ab52-c4764683227a)\
Add a JoinEUI that is unique.\
After that you can test the code!

## For ABP devices
once the device is registered, go to Settings, then scroll down to Network Layer and Expand. Scroll down to Advanced MAC Settings and check "Resets Frame Counters"\
![image](https://github.com/user-attachments/assets/a0b981a7-dacf-468d-82eb-e64a04a3cdbe)

## Setup Payload Formatter

A payload formatter will need to be set up to convert the data from the sensors into a payload the backend can read.

![image](https://github.com/user-attachments/assets/0b7b91ad-209c-428d-8d3a-8bc3965dbd70)

### Weather-Station-01
```
function Decoder(bytes, port) {
  if (bytes.length !== 10) {
    return null; // Invalid payload length
  }

  let decoded = {};

    let tempRaw = (bytes[1] << 8) | bytes[0];
    let pressRaw = (bytes[3] << 8) | bytes[2];
    let windSpeedRaw = (bytes[5] << 8) | bytes[4];
    let rainRaw = (bytes[7] << 8) | bytes[6];
    let windDirRaw = (bytes[9] << 8) | bytes[8];

    let temperature = (tempRaw & 0x8000) ? -(0x10000 - tempRaw) : tempRaw;
    let pressure = (pressRaw & 0x8000) ? -(0x10000 - pressRaw) : pressRaw;
    let windSpeed = (windSpeedRaw & 0x8000) ? -(0x10000 - windSpeedRaw) : windSpeedRaw;
    let rain = (rainRaw & 0x8000) ? -(0x10000 - rainRaw) : rainRaw;
    let windDir = (windDirRaw & 0x8000) ? -(0x10000 - windDirRaw) : windDirRaw;
    
    decoded.temperature = temperature / 100.0; // Assuming the temp is in hundredths of degrees
    decoded.pressure = pressure; // Pressure in Pa or other unit
    decoded.windSpeed = windSpeed / 100.0; // Assuming the wind is in hundredths of m/s
    decoded.rain = rain; // rain in mm
    decoded.windDir = windDir; // Assuming the temp is in hundredths of degrees

  return decoded;
}
```

### Gas-Sensor-01
```
function Decoder(bytes, fPort) {
    var co2 = (bytes[0] | (bytes[1] << 8)); // Combine low and high bytes for CO2
    var tvoc = (bytes[2] | (bytes[3] << 8)); // Combine low and high bytes for TVOC
    
    return {
        co2: co2,
        tvoc: tvoc
    };
}
```

### Temp-Humidity
```
// Decoder for the payload
function decodeUplink(input) {
  var bytes = input.bytes;
  // Extract humidity (first 2 bytes)
  var humidity = ((bytes[1] << 8) | bytes[0]) / 100;
  // Extract temperature (next 2 bytes)
  var temperature = ((bytes[3] << 8) | bytes[2]) / 100;
  // Return the decoded data as a JSON object
  return {
    data: {
      humidity: humidity,
      temperature: temperature
    }
  };
}
```

### Dust-Sensor-01
```
function Decoder(bytes, port) {
  var dustDensity = (bytes[0] | (bytes[1] << 8)) / 100; // Decode the payload
  return {
    dustDensity: dustDensity
  };
}
```