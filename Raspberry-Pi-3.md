# How we are using this and why?
We decided to set up a Raspberry Pi (3) to be our gateway between our weather station and GitHub repo. This means we can deploy code to our sensors via it remotely to avoid restrictions on going up to the roof.

## Set up
We re-imaged the Pi and set up ssh keys with `ssh-keygen -f raspberry<name>`