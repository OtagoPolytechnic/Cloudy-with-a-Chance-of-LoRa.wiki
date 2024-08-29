weather.op-bit.nz

## Install Nginx webserver
`sudo apt update`\
`sudo apt install nginx`\
`sudo systemctl start nginx`\
`sudo systemctl enable nginx`\
![image](https://github.com/user-attachments/assets/92053983-73e8-4621-8bda-167054a73492)

Change firewall settings to allow HTTP and HTTPS\
`sudo ufw allow 'Nginx Full'`\
![image](https://github.com/user-attachments/assets/be356104-eee8-42e5-b5f8-046f86925780)

## Set up React app
Install NPM and nodeJS.\
`sudo apt install nodejs npm`\
Verify with `node -v npm -v`
![image](https://github.com/user-attachments/assets/7975b126-75b2-4beb-964a-240536c7d189)

Create a configuration file for the app.\
`sudo vim/etc/apache2/sites-available/lora-app.conf`

`sudo ln -s /etc/nginx/sites-available/weather.op-bit.nz /etc/nginx/sites-enabled/`

![image](https://github.com/user-attachments/assets/418e878c-f6d5-45bc-9f58-8ec1c8d51dba)

## Set up SSL certificates
