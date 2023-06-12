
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

` wget https://github.com/xXTeraXx/Tucana/releases/download/v2.3/mercury-tucana-2.3.tar.xz.aa && wget https://github.com/xXTeraXx/Tucana/releases/download/v2.3/mercury-tucana-2.3.tar.xz.ab && https://github.com/xXTeraXx/Tucana/releases/download/v2.3/mercury-tucana-2.3.tar.xz.ac && wget https://github.com/xXTeraXx/Tucana/releases/download/v2.3/mercury-tucana-2.3.tar.xz.ad  `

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

Untar the files, note if you have made modifications to already existing packages, this WILL overwrite them

` cat mercury-tucana-2.3.* | tar -xzvf - `

**On the clients**  
Run mercury-update  
` sudo mercury-sync && sudo mercury-update `

# Updating (Weekly updates)
Weekly updates are not like regular updates, in that the entire repo is not updated to save space and bandwidth
Every weekly update will ship with a tar.xz with 2 folders, packages, and depends

**Download the update tar using wget or another web tool and place it in the same directory as the `mercury` repo folder**

**First move and extract the depends.tar.xz file from the update tar to the main mercury repo**  
`cp mercury-update-$VERSION/depends.tar.xz mercury/depend`  
`cd mercury/depend`  
`tar -xvf depends.tar.xz `  
`cd ../../`

**Then copy the new packages over**  
`cp mercury-update-$VERSION/packages/* mercury/packages/`  

**Finally, resign the repo and update the available packages list**  
`cd mercury`  
`sudo ./rebuild-repo.sh

Wait until that is complete and start the repo server back up, on the Tucana Systems run  
`sudo mercury-sync && sudo mercury-update`   
To update the systems
