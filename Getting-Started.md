# Getting Started with your Spreedbox

## Setting up

To setup the Spreedbox a network connection is required. The Spreedbox has integrated Ethernet which is configured to use DHCP by default and try to register as host `spreedbox` in your network.

Every time the Spreedbox is not connected to Ethernet and no other network configuration can be established after one minute, the Spreedbox will automatically start an encrypted Wi-Fi hotspot with the SSID `spreedbox`. See <a href="#wifi">Setup with Wi-Fi</a> for details.

<a name="quickstart"></a>
## Quick start

1. Connect your Spreedbox to Ethernet.
2. Open up a web browser and access [https://spreedbox/](https://spreedbox/).
3. Accept self signed TLS certificate.
4. Create initial user account.
5. Start using your Spreedbox.

<a name="starting"></a>
## Starting the Spreedbox

To start the Spreedbox, just connect it to power using the power supply shipped together with the Spreedbox. The Spreedbox LEDs will start flashing red after about 20 seconds which indicates that the Spreedbox is preparing itself. 

On first boot, the Spreedbox will automatically generate keys and certificates for the various encrypted services. This includes a self-signed TLS certificate and the SSH server keys. First boot might take a while. 

When finished preparing, the Spreedbox LEDs will be a steady light blue (the Spreed.ME color). This LED state is the normal operation default state and your Spreedbox will usually show this color.

<a name="lan"></a>
### Setup with LAN

After having plugged in a network cable into the Ethernet connector of the Spreedbox, DHCP will be used to obtain the network configuration. The MAC address of the Spreedbox is printed on the label which was shipped together with the Spreedbox. The Spreedbox will try to register itself as `spreedbox` in the network. So either use this name to connect or check your router for the IP address that was given to the Spreedbox. All further steps assume that the Spreedbox is reachable as `spreedbox` in the local network. If not, replace the hostname with the IP address as given by your router in the examples below.

To continue setting up your Spreedbox, you need a web browser. Either use a PC or a smartphone. Make sure this device is in the same network as your Spreedbox and open up the web address [https://spreedbox/](https://spreedbox/). This will show the Owncloud sign-in page where you will have to create the initial administrator user account. Enter a username and password of your choice and the basic Spreedbox setup is done.

[[images/owncloud-sign-in.png]]

<a name="wifi"></a>
### Setup with Wi-Fi

Note: **Setup with Wi-Fi is currently beta. If you have problems, try to setup with LAN and update the Spreedbox software.**

In case you cannot set up the Spreedbox with Ethernet, the Spreedbox
will automatically start a Wi-Fi hotspot after one minute if no network link can be detected. This Wi-Fi hotspot can only be used to complete and change the Spreedbox network configuration.

The Wi-Fi hotspot is using WPA2 encryption with a pre-shared key (WPA2 personal). The Wireless Password is device dependend and printed on the label which is shipped with your Spreedbox.

Join the Wi-Fi with a device with a web browser (eg. PC or Smartphone) and access the Spreedbox Setup web interface at [http://spreedbox:8000/](http://spreedbox:8000). Continue with <a href="#change-network-configuration">Change network configuration</a>.

<a name="change-network-configuration"></a>
### Change network configuration

To modify the Spreedbox configuration, a setup web interface is available on [http://spreedbox:8000/](http://spreedbox.8000). It will automatically start a setup wizard to configure the Spreedbox. 

[[images/setup-wizard-start.png]]

#### Spreedbox Name

The name of your Spreedbox is the name how it is reachable in the network.

[[images/setup-wizard-spreedbox-name.png]]

#### Network connection

You have to choose what kind of network connection you want to use with your Spreedbox. If the USB Wi-Fi adapter is plugged in you can have the Spreedbox join any Wi-Fi you want. Otherwise only the Ethernet option is available. 

[[images/setup-wizard-network-connection.png]]

#### Wi-Fi

If you have selected a Wi-Fi interface to configure, the Spreedbox will automatically scan for available Wi-Fi networks and show a list. Select the Wi-Fi network to join and enter the required credentials.

[[images/setup-wizard-network-wifi.png]]

#### Network configuration

The Spreedbox can use automatic configuration via DHCP (default) or a static network configuration. Use DHCP if unsure.

[[images/setup-wizard-network-configuration.png]]

#### Overview

Before applying the new settings, the Spreedbox Setup web interface will show a overview where you can double check the settings. Fear not, the Spreedbox does check the settings and revert them incase they do not work after 1 minute. At your option you can disable this safety check as well.

[[images/setup-wizard-save-overview.png]]

Once you hit the Save button, the configuration is applied and a counter will show up while the validation is in progress. If everything goes all right, a success page will show.

[[images/setup-wizard-graceful-start.png]]

Make sure that your PC/Smartphone is in the same network as the one you just configured. You have 60 seconds time to do the change. Do not press reload while the gracefull timer is running.

In case that you chose DHCP to configure the Spreedbox, the hostname will be used to verify that the new network configuration does work. If your network or DHCP server does not support hostname assignment, you either have to set up DNS in your router for the Spreedbox (and use the that name as Spreedbox name) or disable the validation.

[[images/setup-wizard-finished.png]]

<a name="reset-network-configuration"></a>
### Reset Spreedbox network configuration

In case that you have lost access to the Spreedbox because of a no longer working network configuration, remember that after one minute the Spreedbox will launch a Wi-Fi hotspot.

If that does not help, remove the SD-Card from the Spreedbox and plug it into your computer. On the first partition, create a file `reset-network-configuration` (It is a partition with Windows vfat file system). When the Spreedbox detects that file on boot, it will automatically reset the network configuration to the defaults and then remove the file.







