# Requirements:  
 **Minimum**:  
> CPU: 64 Bit CPU with SSE3  
> RAM: 512M (Any speed)  
> Storage: 2GB for base 8GB+ for usable system  
 
> Working Linux/Unix Install with basic GNU Utils (Can Be Live, the arch live usb works great)
> Bash 5.0 + (Older versions might work but have not been tested)  
> wget (for sync)  
> Tar with Xz support
TLDR: Any PC running linux made after 2009

  >
  
**Recommended:**  
> CPU: 64 Bit CPU with AVX (For QT and Boost and OBS)  
> Ram: 2GB DDR3 or newer  
> Storage:20GB (for cache)  
> TLDR: Any PC made after 2013  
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

`wget https://github.com/xXTeraXx/Tucana/releases/download/v1.0-prerelease3/mercury.tar.xz.part00 && wget https://github.com/xXTeraXx/Tucana/releases/download/v1.0-prerelease3/mercury.tar.xz.part01 &&  && cat mercury.tar.xz* | tar -xvf -`

From there install python ([Windows](https://www.python.org/downloads/release/python-3104/), [Mac](https://www.python.org/downloads/macos/), [Linux](https://pkgs.org/search/?q=python3))

Then `cd` into the directory you uncompressed the archive, for windows it is highly recommended you keep it in your C:\ directory for simplicity.  For Linux your home directory is good for simplicity or for security keep the repo in /etc/mercury or /opt/mercury

Once in start the python http server with, 

Linux & Mac: `sudo python3 -m http.server`  
Windows: `py -3 -m http.server`

This is a BAREBONES setup, for a much better more long-term, more maintainable setup see the repo configuration page.

## Minimal Repo Setup on the Same Computer (NOT RECOMMENDED) 
Install Python in your Live Enviorment, for arch it is `pacman -S python3` and for Debian based distros it is `sudo apt install python3`

Get the repo from github,  

`wget https://github.com/xXTeraXx/Tucana/releases/download/v1.0-prerelease3/mercury.tar.xz.part00 && wget https://github.com/xXTeraXx/Tucana/releases/download/v1.0-prerelease3/mercury.tar.xz.part01 &&  && cat mercury.tar.xz* | tar -xvf -`

**REMINDER**  
The Repo takes up a little under 5GB of storage space, on a Live USB or Live Boot Environment EVERYTHING that is modified gets stored on RAM.  In short, you need MORE than 7 GB of ram free after booting up the OS  to actually finish the install.  An alternate method is to run it on a different system or use another USB drive for the repo.

`cd mercury`
Then run 
`sudo python3 -m http.server` if you are on a terminal only live usb you should use screen instead to run it in the background, install [screen](https://command-not-found.com/screen), and use this command `sudo screen -dmS http python3 -m http.server`  

## Installing mercury and the base system
Partition your drive
`mkfs.ext4 /dev/XXXXX`
For EFI also add an EFI partition
`mkfs -t vfat /dev/XXXXX`

Mount the main drive (efi will be mounted after base install)
`mount /dev/XXXXX /mnt`

Clone this repo and cd into it for a base mercury install
`git clone https://github.com/xXTeraXx/Tucana.git && cd Tucana/mercury`

**Change the REPO variable in the install and sync script(Edit them with a text editor)**


Install the base package and the kernel, if you didn't mount in /mnt change the install path in the sync and install script (DO NOT ADD ANY OTHER PACKAGES)

`sudo ./mercury-sync`  
`sudo ./mercury-install base linux-tucana`

Then Mount the EFI Partition **If you have one**
`sudo mkdir -p /boot/efi`
`sudo mount /dev/XXXXXX /boot/efi`

Generate the fstab file
 
```
cat > /mnt/etc/fstab << "EOF"
# Begin /etc/fstab                                                         

/dev/XXXXX     /            ext4   defaults            1     1
# /dev/XXXXX     /            vfat   rw,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro  0 2

# /dev/XXXXX     swap         swap     pri=1               0     0

# End /etc/fstab
EOF
```
You can also use UUIDs or arch's [genfstab](https://command-not-found.com/genfstab) command  

# Chrooting in
Bind mount the temporary file systems  

`sudo mount --bind /dev /mnt/dev `  
`sudo mount --bind /proc /mnt/proc `  
`sudo mount --bind /sys /mnt/sys`

Do a simple chroot (yes I know its bad but it works)  
`sudo chroot /mnt`  

Set the root password (sudo is used throughout this guide because of /usr/sbin path searching in a non login root shell)  
`sudo passwd`

Change the mercury REPO variable (yes vim is the only text editor installed out of the box deal with it, nano is in the mercury repo)
`sudo vim /usr/bin/mercury-sync`  
`sudo vim /usr/bin/mercury-install`  

Install Grub
**EFI**  
`sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=tucana /dev/XXXXX`  
 
**Legacy**  
`sudo grub-install --target=i386-pc /dev/XXXXX`  

**Make Initramfs**   
`cd /boot && mkinitramfs 5.18.0-tucana`  


**Configure grub (All systems)**
`grub-mkconfig -o /boot/grub/grub.cfg`  


**OPTIONAL Creating a new sudo user**  
`sudo useradd -m USERNAME`  
`sudo passwd USERNAME`  
`sudo gpasswd -a USERNAME wheel`

Congratulations, you have finished the tucana manual install process.  If you setup a local repo make sure to redo it on your finished system, if you used an alternate system check the Repo Configuration page.   In the coming days I hope to add initramfs support, better group adding, removal support for mercury and locale options.  



