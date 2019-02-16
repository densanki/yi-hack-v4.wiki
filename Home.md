# Welcome to the yi-hack wiki!

## Please review also the repos for information

Old version from my point very stable with frontend
[shadow-1/yi-hack-v3](https://github.com/shadow-1/yi-hack-v3)

New setup for better generating the firmware still experimental
This densanki/yi-hack-v4 a fork from this repo.
[TheCrypt0/yi-hack-v4](https://github.com/TheCrypt0/yi-hack-v4)

## Tested Cameras
* YI Outdoor Camera 1080p working
  
  Needed images are rootfs_h30 and home_h30
* YI Cloud Dome Camera 1080p working

  Needed images are rootfs_y19 and home_y19

densanki info: I can't test other cameras because I don't have them.
I would redirect the people for other cameras to old repos.

## System Settings
Installed editor vi

* change hostname > /etc/hostname 
  
  If you have multiple cameras with same hostname it will not work

* change system configuration > /home/yi-hack-v4/etc/system.conf

```
HTTPD=yes
TELNETD=yes
DROPBEAR=yes
FTPD=yes
PROXYCHAINSNG=no
CHECK_UPDATES=yes
```
* set new ssh root password > passwd

## Flash camera
You must use a mirco sd card and place the images on the card and put it on the camera.
After 30sec of yellow flashing the new firmware is placed.
You can remove the images then from the sd card and also the sd card from the camera if not used to save videos or place addtional libs and scripts.
**Warning: This firmare is still experimental and can break your hardware.**

## Creating Images Setup
Installation Hints for creating home and root files for the specific cameras.

**Dependencies**
[neededPackages.md](https://github.com/densanki/yi-hack-v4/blob/master/scripts/neededPackages.md)

**Install Tutorials for Hi SDK Setup**

[China Helpful Steps](https://www.cnblogs.com/Ocean-Star/p/8902397.html)

[English Helpful Steps](http://www.programmersought.com/article/933051736/)