Ensure docker is installed on the system you are using. [Docker website is here.](https://www.docker.com/)
## Backend
```
# backend/Dockerfile
# Use an official Node.js runtime as a parent image
FROM node:20.13.1

# Working directory in the container
WORKDIR /Cloudy-with-a-Chance-of-LoRa/backend

# Copy the package.json and package-lock.json files
COPY backend/package*.json ./

# Install dependencies
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
RUN source ~/.bashrc
RUN nvm install 20.13.1

# Copy the rest of the application code
COPY backend/ .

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
WORKDIR /Cloudy-with-a-Chance-of-LoRa/backend

# Copy the package.json and package-lock.json files
COPY frontend/package*.json ./

# Install dependencies
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
RUN source ~/.bashrc
RUN nvm install 20.13.1

# Copy the rest of the application code
COPY frontend/ .

# Build the frontend application
RUN npm run build

# Install a lightweight HTTP server to serve the build
RUN npm install -g serve

# Serve the build directory
CMD ["serve", "-s", "build", "-l", "42335"]
```

Manual image run frontend command.\
`docker run -d --name frondend-container --network my-network -p 42335:80 <image name>`




