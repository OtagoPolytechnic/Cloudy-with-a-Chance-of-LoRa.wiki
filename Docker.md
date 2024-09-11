Ensure docker is installed on the system you are using. [Docker website is here.](https://www.docker.com/)

# Current Docker 
Current FullStack:
```
# frontend/Dockerfile
# Use an official Node.js runtime as a parent image
FROM node:20.13.1

# Set the working directory in the container
WORKDIR /Cloudy-with-a-Chance-of-LoRa/fullstack

# Copy the package.json and package-lock.json files
COPY /package*.json ./

# Install NVM and Node.js
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash && \
    export NVM_DIR="$HOME/.nvm" && \
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" && \
    nvm install 20.13.1 && \
    nvm use 20.13.1 && \
    nvm alias default 20.13.1 && \
    npm install pg pg-promise && \
    npm i dotenv

# Copy the rest of the application code
COPY . .

# Build the fullstack application
RUN npm run build

EXPOSE 80
EXPOSE 443

CMD ["npm", "run", "start"]
EXPOSE 3000
```

Dockercompose:
```
version: '3.8'

services:
  backend:
    build:
      context: ./fullstack
    restart: always
    ports:
      - "3000:3000"
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```



## Old
### Backend
```
# backend/Dockerfile
# Use an official Node.js runtime as a parent image
FROM node:20.13.1

# Working directory in the container
WORKDIR /Cloudy-with-a-Chance-of-LoRa/backend

# Copy the package.json and package-lock.json files
COPY /package*.json ./

# Install NVM and Node.js
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash && \
    export NVM_DIR="$HOME/.nvm" && \
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" && \
    nvm install 20.13.1 && \
    nvm use 20.13.1 && \
    nvm alias default 20.13.1

# Copy the rest of the application code
COPY . .

EXPOSE 3000

# Run the application
CMD ["npm", "run", "start"]
```
`docker build -t cloudy-with-a-chance-of-lora -f backend/Dockerfile .`

![image](https://github.com/user-attachments/assets/9cff1e68-fc25-4daa-b359-8ce40c85dc0a)

## Frontend
```
# frontend/Dockerfile
# Use an official Node.js runtime as a parent image
FROM node:20.13.1

# Set the working directory in the container
WORKDIR /Cloudy-with-a-Chance-of-LoRa/frontend

# Copy the package.json and package-lock.json files
COPY /package*.json ./

# Install NVM and Node.js
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash && \
    export NVM_DIR="$HOME/.nvm" && \
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" && \
    nvm install 20.13.1 && \
    nvm use 20.13.1 && \
    nvm alias default 20.13.1

# Copy the rest of the application code
COPY . .

# Build the frontend application
RUN npm run build

# Install a lightweight HTTP server to serve the build
RUN npm install -g serve

EXPOSE 80
EXPOSE 443

# Serve the build directory
CMD ["serve", "-s", "build", "-l", "42335"]
```
## Docker Compose
```
version: '3.8'

services:
  backend:
    build:
      context: ./backend
    restart: always
    ports:
      - "3000:3000"
    networks:
      - app-network

  frontend:
    build:
      context: ./frontend
    restart: always
    ports:
      - "42335:42335"
    depends_on:
      - backend
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```
Install prerequesites.\
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`\
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`\
Update package index again `sudo apt update`\
Install docker `sudo apt install docker-ce`\
![image](https://github.com/user-attachments/assets/97627d33-98a3-40da-b6b9-51b21dcb2ac3)

Manual image run frontend command.\
`docker run -d --name frondend-container --network my-network -p 42335:80 <image name>`




