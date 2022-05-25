# Requirements:  
 **Minimum**:  
> CPU: 64 Bit CPU with SSE3  
> RAM: 512M (Any speed)  
> Storage: 2GB for base 8GB+ for usable system  
 
> Working Linux/Unix Install with basic GNU Utils (Can Be Live, the arch live usb works great)
> Bash 5.0 + (Older versions might work but have not been tested)  
> wget (for sync)  
> Tar with Xz support
TLDR: Any PC running linux cerca 2009

  >
  
**Recommended:**  
> CPU: 64 Bit CPU with AVX (For QT and Boost and OBS)  
> Ram: 2GB DDR3 or newer  
> Storage:20GB (for cache)  
> TLDR: Any PC Cerca 2013  
> Git
  
> Working Linux/Unix Install with basic GNU Utils (Can Be Live, the arch live usb works great)
> Bash 5.0 + (Older versions might work but have not been tested)  
> wget (for sync)  
> Tar with Xz support
> Git 

>

# Installation
If you have ever installed arch before you will feel right at home, it is a bit more complicated though...  First partition the drive using your favorite partitioner ie. `cfdisk fdisk cgdisk` or any GUI based partition manager.  

## Minimal Repo Setup on an alternate computer (RECOMMENDED)
This will require ANY system (including windows or mac) that can run a webserver and decompress a tar.xz (This guide will demonstrate it using the python3 http server).  Linux is recommended however. 

Download the mercury repo from [releases](https://github.com/xXTeraXx/Tucana/releases/) (it is about 5 GB uncompressed)
For Linux Systems you can run this command to download and uncompress the entire archive at once

`wget https://github.com/xXTeraXx/Tucana/releases/download/v1.0-prerelease/mercury.tar.xz && tar -xvf mercury.tar.xz`

From there install python ([Windows](https://www.python.org/downloads/release/python-3104/), [Mac](https://www.python.org/downloads/macos/), [Linux](https://pkgs.org/search/?q=python3))

Then `cd` into the directory you uncompressed the archive, for windows it is highly recommended you keep it in your C:\ directory for simplicity.  For Linux your home directory is good for simplicity or for security keep the repo in /etc/mercury or /opt/mercury

Once in start the python http server with, 

Linux & Mac: `sudo python3 -m http.server`  
Windows: `py -3 -m http.server`

This is a BAREBONES setup, for a much better more long-term, more maintainable setup see the repo configuration page.

## Minimal Repo Setup on the Same Computer (NOT RECOMMENDED) 
Install Python in your Live Enviorment, for arch it is `pacman -S python3` and for Debian based distros it is `sudo apt install python3`

Get the repo from github,  

`wget https://github.com/xXTeraXx/Tucana/releases/download/v1.0-prerelease/mercury.tar.xz && tar -xvf mercury.tar.xz`  

** REMINDER **
The Repo takes up a little under 5GB of ram, on a Live USB or Live Boot Environment EVERYTHING that is modified gets stored on RAM.  In short, you need MORE than 7 GB free after booting up the OS and then some to actually finish the install.  An alternate method is to run it on a different system or use another USB drive for swap space.

`cd mercury`
Then run 
`sudo python3 -m http.server` if you are on a terminal only live usb you should use screen instead to run it in the background, install [screen](https://command-not-found.com/screen), and use this command `sudo screen -dmS http python3 -m http.server`  

## Installing mercury and the base system
Partition your drive
mkfs.ext4 /dev/XXXXX
FOr EFI also add an EFI partition

Clone this repo and cd into it for a base mercury install
`git clone https://github.com/xXTeraXx/Tucana.git && cd Tucana/mercury`