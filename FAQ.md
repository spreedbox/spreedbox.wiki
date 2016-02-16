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

## How can I access the Spreedbox from the internet?

See the instructions at [[Connect to the internet]] for further details.

## Why do I get a certificate warning when accessing the Spreedbox?

The Spreedbox uses a self-signed certificate by default, which needs to be manually trusted in the browser. For production use, we recomment getting a hostname that can be reached from the internet (e.g. from some dynamic dns provider) and then [[generate a "Let's Encrypt" certificate]] that is automatically trusted by all browsers.
