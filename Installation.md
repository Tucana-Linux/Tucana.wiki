# Requirements:  
 **Minimum**:  
> CPU: 64 Bit CPU with SSE3  
> RAM: 512M (Any speed)
> Storage: 8GB for base 12-15GB+ for usable system  
TLDR: Any PC made after 2006  
> A 100 MBPS connection to your repo server  

  
**Recommended:**  
> CPU: 64 Bit CPU with AVX (For QT and Boost and OBS)  
> Ram: 2GB DDR3 or newer  
> Storage:20GB (for cache)  
> TLDR: Any PC made after 2013  
> A 1 Gigabit connection to your repo server 
  

# Installation
# Repo
Before installing make sure to setup a repo on a separate pc or on the install PC, the install cannot proceed without it 


## "Burning" The ISO

The ISO can be 'burned' onto a USB flash drive or a disc using a program like rufus for windows, or Etcher for linux.  You can also use ventoy, the iso has full efi support and does NOT support persistent storage (Data will be wiped after a reboot).  

## Simple Install

The installer as of version 1.0 is a bit buggy, in the future I hope to have a ncurses/dialog based installer or even a calamares installer if I get around to making the modules (calamares is in the repo).  

First things first, boot up the iso, if you don't know how there are many guides on youtube or other places for every machine from a baked potato from 2004 all the way to systems/motherboards that came out yesterday, figure it out.  

Once you boot up the ISO, you will have to partition your disk.  You can do this using cfdisk or gparted (On the live disk)

To start the installation process open up a terminal and run `sudo ./tucana-installer.sh` be careful with all of your options, most of them will NOT give you a second try, if the installation fails for whatever reason make sure that you are connected to internet BEFORE starting (It pulls mercury-install and sync from github) and that your repo can be reached.  If the installation fails **reboot** and try again.

**Note** - The getting dependencies step for packages might take a little bit, and is dependent on the single-threaded performance of your CPU, if it's stuck there, give it up to 10 minutes before stopping the process.

# Using a separate home directory or different locale

Home: Install using the normal procedure once booted, edit the /etc/fstab file and add   

`UUID=$UUIDGOESHERE      /home           ext4            rw,relatime     0 2`

to get your uuid do sudo blkid

Locales: There is no support for adding locales at this time

## Sudo password for ISO
The Sudo password for the iso is 'tucana'