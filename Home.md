# Welcome to the yi-hack-v4 wiki!

## Tested Cameras
* YI Outdoor Camera 1080p working
  
  Needed images are rootfs_h30 and home_h30
* YI Cloud Dome Camera 1080p testing

densanki info: I can't test other cameras because I don't have them.

## System Settings
Installed editor vi

* change hostname > /etc/hostname 
* change system > /home/yi-hack-v4/etc/system.conf
* set new ssh root password > passwd root

## Flash camera
You must use a mirco sd card and place the images on the card and put it on the camera.
After 30sec of yellow flashing the new firmware is placed.
You can remove the images then from the sd card and also the sd card from the camera if not used to save videos or place addtional libs and scripts.
**Warning: This firmare is still experimental and can break your hardware.**

## Creating Images Setup
Installation Hints for creating home and root files for the specific cameras.

**Dependencies**

[https://github.com/densanki/yi-hack-v4/blob/master/scripts/neededPackages.md](neededPackages.md)

**Install Tutorials for Hi SDK Setup**

[China https://www.cnblogs.com/Ocean-Star/p/8902397.html](https://www.cnblogs.com/Ocean-Star/p/8902397.html)

[English http://www.programmersought.com/article/933051736/](http://www.programmersought.com/article/933051736/)