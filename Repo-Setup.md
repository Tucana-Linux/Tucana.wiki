
# Repo Setup (Simple)

## About and Depends
At its core, the Tucana Repo is a webserver, more specfically a download server.  It can be hosted in the cloud on a RPI or on the same computer that you want to install on.   

The simple setup is just a very simple implementation, no https, no download rate limits, and it works on basically any system with Python Installed.

To begin install **screen** and **python3** on whatever machine you are going to put the repo onto, the tucana iso has these preinstalled, keep in mind that uncompressed the repo is about 8 gigabytes.  Here are the commands for some major linux distros 

Debian/Ubuntu (apt pkg manager)
` sudo apt install python3 screen `  

Arch 
` sudo pacman -S python3 screen `


##  Downloading and Starting the Repo

**WARNING** - Doing this on the Tucana ISO or any other live iso WITHOUT connecting a external drive will require at least 16 Gigabytes of free ram, use another flash drive for a temporary repo if you can


Download the latest version of the Repo from the [releases page](https://github.com/xXTeraXx/Tucana/releases/) and untar it by running this command

` wget https://github.com/xXTeraXx/Tucana/releases/download/v1.1/mercury.tar.xz.aa && wget https://github.com/xXTeraXx/Tucana/releases/download/v1.1/mercury.tar.xz.ab `

` cat mercury-tucana-2.3.tar.* | tar -xzvf - `

Change the directory into the repo

` cd mercury ` 

Make a script to make this easier

> sudo echo '#!/bin/bash  
> python3 -m http.server 80' > repo-start

Make the script executable 

` sudo chmod +x repo-start `

Run the script in screen 

` sudo screen -dmS web ./repo-start `

You have to run this every time that the server starts up, or make a systemd service to do that, when the Tucana installer asks for the repo URL put in your server http://server-ip:port

# Updating

Download the latest version of the repo    
  
` wget https://github.com/xXTeraXx/Tucana/releases/download/v1.1/mercury.tar.xz.aa && wget https://github.com/xXTeraXx/Tucana/releases/download/v1.1/mercury.tar.xz.ab `

Untar the files, note if you have made modifications to already existing packages, this WILL overwrite them

` cat mercury-tucana-2.3.* | tar -xzvf - `

**On the clients**  
Run mercury-update  
` sudo mercury-sync && sudo mercury-update `