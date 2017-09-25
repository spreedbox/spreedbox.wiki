## What is the default SSH username and password?

The default SSH username is `spreedbox` with password `spreedbox`.

## What is the default root password?

The user `root` doesn't have a password set by default. You can use `sudo` as user `spreedbox` to run any commands that require superuser permissions. See the [Ubuntu Wiki](https://help.ubuntu.com/community/RootSudo) for further information.

Note that login as `root` either directly or through SSH is disabled for [security reasons](http://askubuntu.com/q/16178/268767). If you really want to change this, you can use [this tutorial](http://askubuntu.com/a/44419/268767).

## What is the IP address of the Spreedbox?

The default configuration uses DHCP for Ethernet. So the IP address is assigned by your DHCP server. The Spreedbox tries to register as `spreedbox` on the network. On some Windows installations it might be necessary to add `.local` to the hostname, so the Spredbox must be accessed as `spreedbox.local` (see [this post](http://stackoverflow.com/questions/330395/dns-problem-nslookup-works-ping-doesnt) for details).

When the Spreedbox has no network connection, it starts a Wi-Fi hotspot where the hostname is also `spreedbox` with IP `192.168.43.1`.

## How can the Spreedbox network configuration be changed?

We recommend to follow the [[Getting-Started]] instructions for setting up the network details.

## How can I enable/disable SSH through the browser?

Open the configuration page of your Spreedbox and check "SSH". See [Enable SSH](https://github.com/spreedbox/spreedbox/wiki/Enable-SSH) for a step-by-step tutorial.

## How can I reset the network configuration?

Remove the SD card from the Spreedbox and create a file `reset-network-configuration` on the first partition of the Spreedbox SD card (Windows VFAT file system). Then boot the Spreedbox with that file in place and it will automatically reset the network configuration to the factory defaults (Ethernet will use DHCP).

## What network ports are used by the Spreedbox?

The Spreedbox uses port 80/tcp and 443/tcp for the setup and web user interface. The SSH server is running on port 22/tcp.

See [[Run webserver on custom ports]] on how the ports can be changed.

## How can I upgrade the Spreedbox software?

See the instructions at [[Software Update]] or [[Firmware Upgrade]].

## How can I access the Spreedbox from the Internet?

To access the Spreedbox from the Internet and to meet up or share files with external users, forward port 80/tcp and port 443/tcp from your Internet router to the Spreedbox. See [[Connect from the Internet]] for instructions.

## Why do I get a certificate warning when accessing the Spreedbox?

Spreedbox automatically created a self-signed SSL certificate on first boot. This certificate is unknown to your browser and thus is not automatically trusted. You can either trust the generated certificate or create and install a certificate signed by a trusted CA. We recommend to get a hostname that can be reached from the Internet (e.g. by using a dynamic DNS provider) and then [[Generate a Let's Encrypt certificate]] which is automatically trusted by all browsers. The certificate, key and chain for the Spreedbox SSL certificate is in the `/etc/nginx/certs` folder.

## Where do I download the latest firmware image?

The Spreedbox firmware images are released at the [Spreedbox Firmware](https://github.com/spreedbox/spreedbox-firmware). Find the latest release [here](https://github.com/spreedbox/spreedbox-firmware/releases/latest).

## Some peer connections fail, what can be done?

This is often the case when one peer is on a restricted network. Such networks might have firewall rules which forbid direct peer-to-peer connections. For such users, a TURN server is required. See [[TURN server]] for details and setup instructions.
You should also check your browser extensions as some browser extensions can interfere with the workings of the connection, specifically you should disable any ad blocker extensions.
