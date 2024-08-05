# Overview
This database server's goal is to host a Postgres database that recieves data from our sensors hosted with LoRa and be able to take this data and build our own API. We chose Postgres as it is already used by the CO2 team and is easy to set up to go with LoRaWAN. 

# Installation
[Install documentation](https://ubuntu.com/server/docs/install-and-configure-postgresql)

`sudo apt install postgresql`\
![image](https://github.com/user-attachments/assets/f2444a7b-d231-47ea-b3c6-ca5a8e71e9c3)

Connect to the database template with postgres user `sudo -u postgres psql template1`\
`ALTER USER postgres with encryped password 'password';`

## Setting up the database

## Allowing connections