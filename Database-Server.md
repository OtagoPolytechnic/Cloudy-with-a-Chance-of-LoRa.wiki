# Overview
This database server's goal is to host a Postgres database that recieves data from our sensors hosted with LoRa and be able to take this data and build our own API. We chose Postgres as it is already used by the CO2 team and is easy to set up to go with LoRaWAN. 

# Installation
[Install documentation](https://ubuntu.com/server/docs/install-and-configure-postgresql)

`sudo apt install postgresql`\
![image](https://github.com/user-attachments/assets/f2444a7b-d231-47ea-b3c6-ca5a8e71e9c3)

Connect to the database template with postgres user `sudo -u postgres psql template1`\
`ALTER USER postgres with encryped password 'password';`

## Schema

```
-- Create the devices table
CREATE TABLE devices (
    device_id INT PRIMARY KEY,
    device_name VARCHAR(255) NOT NULL
);

-- Create the temperature table
CREATE TABLE temperature (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id INT REFERENCES devices(device_id),
    temperature DECIMAL(5, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

-- Create the pressure table
CREATE TABLE pressure (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id INT REFERENCES devices(device_id),
    pressure DECIMAL(7, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

-- Create the humidity table
CREATE TABLE humidity (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id INT REFERENCES devices(device_id),
    humidity DECIMAL(5, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

-- Create the wind table
CREATE TABLE wind (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id INT REFERENCES devices(device_id),
    wind_speed DECIMAL(5, 2),
    wind_direction DECIMAL(5, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

-- Create the rain gauge table
CREATE TABLE rain_gauge (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id INT REFERENCES devices(device_id),
    rain_gauge DECIMAL(5, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

-- Create the dust table
CREATE TABLE dust (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    device_id INT REFERENCES devices(device_id),
    dust DECIMAL(5, 2),
    PRIMARY KEY (device_id, timestamp),
    UNIQUE (device_id, timestamp)
);

-- Create the cloud images table
CREATE TABLE cloud_images (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP PRIMARY KEY,
    image_data BYTEA
);

-- Create the AI results table
CREATE TABLE ai_result (
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP PRIMARY KEY,
    api_response JSONB NOT NULL
);
```
## Allowing connections
This is stored in the .env file on the server, allowing a postgres connection. 
`DATABASE_URL=postgres://{username}:{password}@{internal ip}:5432/{database name}`\
5432 is the port used for Postgres.
