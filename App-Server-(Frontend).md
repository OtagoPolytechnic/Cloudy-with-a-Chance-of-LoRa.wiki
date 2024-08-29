weather.op-bit.nz

## Install Apache webserver
`sudo apt update`\
`sudo apt install apache2`\
`sudo systemctl start apache2`\
`sudo systemctl enable apache2`
![image](https://github.com/user-attachments/assets/9b6d5d43-d302-4c61-856b-cf56c4e4bf51)

Change firewall settings to allow HTTP and HTTPS\
`sudo ufw allow 'Apache Full'`\
![image](https://github.com/user-attachments/assets/9b77fd2d-bcd1-4994-af4e-7fa7f30547c6)
