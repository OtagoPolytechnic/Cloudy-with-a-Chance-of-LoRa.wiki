Ensure docker is installed on the system you are using. [Docker website is here.](https://www.docker.com/)
In the Backend folder create a Dockerfile and add the following:
```
# Use an official base image
FROM ubuntu:latest

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive

# Install required tools
RUN apt-get update && \
    apt-get install -y \
    git \
    nodejs \
    npm && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Set the working directory
WORKDIR /app

# Clone the repository if it does not already exist
RUN git clone https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa.git . || echo "Repository already cloned"

# Install NPM dependencies
RUN npm install || echo "Failed to install NPM dependencies"

# Expose port (if your application runs on a specific port)
EXPOSE 3000

# Command to run when the container starts
CMD ["bash"]
```
`docker build -t cloudy-with-a-chance-of-lora:latest .`

![image](https://github.com/user-attachments/assets/9cff1e68-fc25-4daa-b359-8ce40c85dc0a)

`




