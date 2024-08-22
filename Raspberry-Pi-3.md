# How we are using this and why?
We decided to set up a Raspberry Pi (3) to be our gateway between our weather station and GitHub repo. This means we can deploy code to our sensors via it remotely to avoid restrictions on going up to the roof.

## Set up - IP and SSH
We re-imaged the Pi and set up ssh keys with `ssh-keygen -f raspberry<name>`

From there we added them to the pi with scp and could ssh in.\
![image](https://github.com/user-attachments/assets/5302da9a-bc26-44b5-95c4-f96833221182)\
`scp -i <connect> <ssh-key>.pub weather@10.118.0.39:~/etc/ssh/`\
We set a static ip by editing the `/etc/network/interfaces` file with: \
![image](https://github.com/user-attachments/assets/e4fa508c-e69f-4bab-b150-df161d1424a0)\
This means we can set it up remotely and it shouldn't try to lease an ip via DHCP. 

SSH via `ssh -i <sshkey> weather@10.118.0.39`

## 