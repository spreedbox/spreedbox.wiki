## What is the default SSH username and password?

The default SSH username is `spreedbox` with password `spreedbox`.
 
## What is the IP address of the Spreedbox?

The default configuration uses DHCP for Ethernet. So the IP address is assigned by your DHCP server. The Spreedbox tries to register as `spreedbox` in the network. 

When the Spreedbox has no network connection, it starts a Wi-Fi hotspot where the hostname is also `spreedbox` with IP `192.168.43.1`.

## How can I reset the network configuration?

Remove the SD card from the Spreedbox and create a file `reset-network-configuration` on the first partition of the Spreedbox SD card (Windows VFAT file system). Then boot the Spreedbox with that file in place and it will automatically reset the network configuration to the factory defaults (Ethernet will use DHCP).

## What network ports are used by the Spreedbox?

The Spreedbox uses port 443/tcp for the main ownCloud user interface. In addition, a setup user interface is running on port 8000/tcp. The SSH server is running on port 22/tcp.

## How can I upgrade the Spreedbox software?

See the instructions at [[Software Update]] or [[Firmware Upgrade]].

## How can I access the Spreedbox from the Internet?

To access the Spreedbox from the Internet and to meet up or share files with external users, forward port 443/tcp and port 80/tcp from your Internet router to the Spreedbox. See [[Connect from the Internet]] for instructions.

## Why do I get a certificate warning when accessing the Spreedbox?

The Spreedbox uses a self-signed certificate by default, which needs to be manually trusted in the browser. For production use, we recommend to gget hostname that can be reached from the Internet (e.g. from by using a dynamic DNS provider) and then [[generate a "Let's Encrypt" certificate]] that is automatically trusted by all browsers. Of course you can also use your own key and certificate in `/etc/nginx/certs`.
