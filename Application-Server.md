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
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash`\
Activate nvm with:\
`source ~/.bashrc`\
Install node and npm:\
`nvm install 20.13.1`\
Verify with `node -v npm -v`\
![image](https://github.com/user-attachments/assets/7975b126-75b2-4beb-964a-240536c7d189)

Create a configuration file for the app.\
`sudo vim /etc/nginx/sites-available/default`
```
server {
        server_name weather.op-bit.nz;

        root /home/IOTWeather/Cloudy-with-a-Chance-of-LoRa/fullstack/; # Path to the build directory
        index index.html;

        # Frontend
        location / {
                proxy_pass http://10.6.0.10:3000;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;

                add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS, PUT, DELETE";
        add_header Access-Control-Allow-Headers "Authorization, Content-Type, X-Requested-With";
        }

        # Backend service
        location /api {
             proxy_pass http://10.6.0.10:3000;
             proxy_set_header Host $host;
             proxy_set_header X-Real-IP $remote_addr;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
             proxy_set_header X-Forwarded-Proto $scheme;

        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS, PUT, DELETE";
        add_header Access-Control-Allow-Headers "Authorization, Content-Type, X-Requested-With";
}
        client_max_body_size 50M;
        # Backend service (FastAPI on /analyze)
    location /analyze {
        proxy_pass http://10.6.0.10:8000/analyze;  # FastAPI service running on port 8000
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        add_header Access-Control-Allow-Origin *;
        add_header Access-Control-Allow-Methods "GET, POST, OPTIONS, PUT, DELETE";
        add_header Access-Control-Allow-Headers "Authorization, Content-Type, X-Requested-With";
    }

    #Certbot configuration for HTTPS
    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot

    ssl_certificate /etc/letsencrypt/live/weather.op-bit.nz/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/weather.op-bit.nz/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
  # Redirect for HTTP to HTTPS
    if ($host = weather.op-bit.nz) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen 80 default_server;
        listen [::]:80 default_server;

    server_name weather.op-bit.nz;
}

```
Activate the conf file:\
`sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/`

To run the build run the commands in frontend to build a live server:\
Change into frontend and run `npm run build`\
Optional: make sure server is installed with: `npm install -g serve`\
`serve -s build -l 42335`\
![image](https://github.com/user-attachments/assets/418e878c-f6d5-45bc-9f58-8ec1c8d51dba)


## Set up SSL certificates
```
sudo apt update
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx
```
Follow the prompts 

![image](https://github.com/user-attachments/assets/7e481e7b-cded-41fe-8ca0-aaef507218cd)

### Resources
https://create-react-app.dev/docs/deployment/

