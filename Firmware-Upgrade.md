The Spreedbox firmware is released as compressed disk image. Download the latest `spreedbox-trusty-armhf.img.xz` firmware file from the [Spreedbox firmware](https://github.com/spreedbox/spreedbox-firmware/releases/latest) latest release page. 

**All data and configuration is lost when you flash the firmware**.

<a name="verify"></a>
## Verify firmware integrity

After you have downloaded the firmware file, you can check its integrity with `sha256sum` (Mac OS and Linux). The correct check sums are found at the [Spreedbox firmware](https://github.com/spreedbox/spreedbox-firmware) project - just make sure you compare with the correct tagged version. Generate the checksum of your downloaded disk image with the `sha256sum` command. If you use Windows, you can get a `sha256sum` utility from [here](http://www.labtestproject.com/files/win/sha256sum/sha256sum.exe).

<a name="extract"></a>
## Extract firmware image

Firmware images for the Spreedbox are compressed with [.xz](https://en.wikipedia.org/wiki/Xz) format. Thus the image needs to be extracted before it can be flashed. Use [7-Zip](http://www.7-zip.org/download.html) on Windows, [The Unarchiver](https://itunes.apple.com/app/the-unarchiver/id425424353?mt=12&ls=1) on Mac OS and `unxz` on Linux.

<a name="flash-windows"></a>
## Flash the SD card using Windows

1. Download the firmware disk image.
1. Extract the image (so you have `spreedbox-trusty-armhf.img`). See <a href="#extract">extract firmware image</a> for details.
1. Insert the SD card into your card reader and check what driver letter it was assigned. You can easily see the driver letter in Windows Explorer.
1. Download [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/). 
1. Extract Win32 Disk Image and run it as Administrator by right-clicking on the extracted file and select 'Run as Administrator'.
1. Select the image file you extracted above.
1. Select the drive letter of the SD card. **Be careful to select the correct drive - if you select the wrong one you destroy the data on your computer's hard disk.**
1. Click write and wait until completed.
1. Eject the SD card.
1. Now you are ready to insert the SD card in the Spreedbox. Continue with [[Getting Started]].

<a name="flash-macos"></a>
## Flash SD card using Mac OS

1. Download the firmware disk image.
1. Extract the image (so you have `spreedbox-trusty-armhf.img`). See <a href="#extract">extract firmware image</a> for details.
1. Open a terminal, then run:

  ```bash
  diskutil list
  ```
  
1. Identify the disk of your SD card. For example `disk5`.
1. Unmount the SD card: 

  ```bash
  diskutil unmount /dev/diskX
  ```
  Replace the X with whatever number you found in the step before.
  
1. Write the firmware image to the SD card:

  ```bash
  sudo dd if=spreedbox-trusty-armhf.img bs=1m of=/dev/rdisk<number from above>
  ```
  
  If this complains with `dd: invalid number '1m'`  you have another
  version of dd installed and need to use `1M`.
  
  This will take a while. You can check the progress by pressing **Ctrl+T**.

1. Eject the SD card.
1. Now you are ready to insert the SD card in the Spreedbox. Continue with [[Getting Started]].
  
There can be many problems with Mac OS when trying to flash disk images. If there are problems, please check other ways to flash disk images on Mac OS by following one of the many methods described [here](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md). 

<a name="flash-linux"></a>
## Flash SD card using Linux

1. Download the firmware disk image.
1. Plug in the SD card into your computer.
1. Identify the SD card device eg. by running `df -h`. The device, which was not there before is your SD card. 
1. Unmount the SD card. If the device shows more than once in the `df -h` output, unmount them all:

  ```bash
  umount /dev/sdXN
  ```
  Where X is the device number, and N is the partition number.
1. Flash disk image to SD card while extracting on the fly:

  ```bash
  xzcat spreedbox-trusty-armhf.img.xz | sudo dd of=/dev/sdX bs=1M oflag=sync
  ```
  
  This will take a while. Alternatively you can install the `pv` utility to monitor progress like this:
  
  ```bash
  xzcat spreedbox-trusty-armhf.img.xz | pv | sudo dd of=/dev/sdX bs=1M oflag=sync
  ```

1. Eject the SD card.
1. Now you are ready to insert the SD card in the Spreedbox. Continue with [[Getting Started]].
