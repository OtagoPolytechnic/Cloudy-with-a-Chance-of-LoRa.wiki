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

## Set up - GitHub connections
`sudo apt update`\
`sudo apt install git`\
![image](https://github.com/user-attachments/assets/0a527330-a64d-4a24-9b68-2c41f21b4a18)

Create a SSH key on the pi and add it to authorised keys, then add it to SSH keys on Github.\
`ssh-keygen -t rsa -f github-key -C "email@email.com"\
`weather@OPweather:~/.ssh $ ssh-add ~/.ssh/github-key`

Follow instructions found here: https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account

### Script and cron job
The following script runs once an hour with the cronjob, pulling from main. 
```
#!/bin/bash

# Directory of Git repository
REPO_DIR="Cloudy-with-a-Chance-of-LoRa/"

# Change to the repository directory
cd ~
cd "$REPO_DIR" || exit

# Pull the latest changes from the remote repository
git pull origin main  # Branch name

cd ~
# Log
echo "$(date): Ran git pull" >> Documents/git-pull.log
```
Change the script to be executable with `chmod +x /Documents/git-pull.sh`
Run the command `crontab -e` and add the following line:\
`0 * * * * /Documents/git-pull.sh` This will run it once every hour.`