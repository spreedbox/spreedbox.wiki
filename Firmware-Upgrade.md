# Upgrade Spreedbox Firmware

The Spreedbox firmware is released as compressed disk image. Download the firmware file and place it into some directory.

## Verify firmware integrity

After you have downloaded the firmware file, you can check its integrity with `sha256sum` (Mac OS and Linux). At the same location where you downloaded the image, there should be a file `SHA256SUMS` which contains the correct check sum of the disk image. Generate the checksum of your downloaded disk image with the `sha256sum` command. If you use Windows, you can get a `sha256sum` utility from [here](http://www.labtestproject.com/files/win/sha256sum/sha256sum.exe).