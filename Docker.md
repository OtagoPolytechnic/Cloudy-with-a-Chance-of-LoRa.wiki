Ensure docker is installed on the system you are using. [Docker website is here.](https://www.docker.com/)
In the Backend folder create a Dockerfile and add the following:
```
# Use an official base image
FROM ubuntu:latest

# Install Git (and any other required tools)
RUN apt-get update && apt-get install -y git

# Set up a working directory
WORKDIR /app

# Clone the repository
RUN git clone https://github.com/OtagoPolytechnic/Cloudy-with-a-Chance-of-LoRa.git .

# Optionally, you can run any setup or build commands here
# RUN make build

# Command to run when the container starts
CMD ["bash"]
```
`docker build -t app-initialisation .`
![image](https://github.com/user-attachments/assets/9cff1e68-fc25-4daa-b359-8ce40c85dc0a)
