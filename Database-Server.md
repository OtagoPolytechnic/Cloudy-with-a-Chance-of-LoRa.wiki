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
    device_id SERIAL PRIMARY KEY,
    device_name VARCHAR(255) NOT NULL
);

-- Create the temperature table
CREATE TABLE temperature (
    id SERIAL PRIMARY KEY,
    device_id INT REFERENCES devices(device_id),
    timestamp TIMESTAMP NOT NULL,
    temperature DECIMAL(5, 2),
    UNIQUE(device_id, timestamp)
);

-- Create the pressure table
CREATE TABLE pressure (
    id SERIAL PRIMARY KEY,
    device_id INT REFERENCES devices(device_id),
    timestamp TIMESTAMP NOT NULL,
    pressure DECIMAL(7, 2),
    UNIQUE(device_id, timestamp)
);

-- Create the humidity table
CREATE TABLE humidity (
    id SERIAL PRIMARY KEY,
    device_id INT REFERENCES devices(device_id),
    timestamp TIMESTAMP NOT NULL,
    humidity DECIMAL(5, 2),
    UNIQUE(device_id, timestamp)
);

-- Create the wind table
CREATE TABLE wind (
    id SERIAL PRIMARY KEY,
    device_id INT REFERENCES devices(device_id),
    timestamp TIMESTAMP NOT NULL,
    wind_speed DECIMAL(5, 2),
    wind_direction DECIMAL(5, 2),
    UNIQUE(device_id, timestamp)
);

-- Create the rain gauge table
CREATE TABLE rain_gauge (
    id SERIAL PRIMARY KEY,
    device_id INT REFERENCES devices(device_id),
    timestamp TIMESTAMP NOT NULL,
    rain_gauge DECIMAL(5, 2),
    UNIQUE(device_id, timestamp)
);

-- Create the dust table
CREATE TABLE dust (
    id SERIAL PRIMARY KEY,
    device_id INT REFERENCES devices(device_id),
    timestamp TIMESTAMP NOT NULL,
    dust DECIMAL(5, 2),
    UNIQUE(device_id, timestamp)
);

-- Create images table
CREATE TABLE cloud_images (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL,
    image_data BYTEA
);

--Create Cloud results table
CREATE TABLE ai_result (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP NOT NULL,
    api_response JSONB NOT NULL -- Store the API response as JSON
);
```
## Allowing connections
This is stored in the .env file on the server, allowing a postgres connection. 
`DATABASE_URL=postgres://{username}:{password}@{internal ip}:5432/{database name}`\
5432 is the port used for Postgres.
