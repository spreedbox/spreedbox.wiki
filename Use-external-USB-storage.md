The built-in storage of the Spreedbox is rather limited, so in most cases, an external USB hard drive is used to store files and images that get uploaded to Nextcloud.

Since [firmware image 20160304](https://github.com/spreedbox/spreedbox-firmware/releases/tag/v20160304) (or software upgrades after March 4th), all necessary components to automatically detect connected USB drives are available.

The following steps make these accessible from Nextcloud:

1. Log in as administrator user to Nextcloud.
2. Select `Apps` from the menu on the top left and enable the application `External storage support`.
3. Switch to the admin settings from the top right menu and select `External storage` on the left.
4. Enter any name at `Folder name` and select `Local` from the `External storage` dropdown. Use `/run/usbmount` for the `Location` field and optionally limit access to some users / groups.
5. Once you connect an external USB drive, it will become available inside the `/run/usbmount` folder and is accessible through the external Nextcloud folder you just created.
6. You can also create additional folders for subpaths of an external drive, use format `/run/usbmount/mydrive/path/to/folder` for the `Location` field in that case.

Please note that file systems vfat, exfat, ntfs, ext2, ext3 and ext4 are currently supported.

Further information is also available at [https://docs.nextcloud.com/server/10/admin_manual/configuration_files/external_storage_configuration.html](https://docs.nextcloud.com/server/10/admin_manual/configuration_files/external_storage_configuration.html)