The Spreedbox is based on Ubuntu Linux 14.04 (trusty) with armhf architecture. It uses the upstream Ubuntu ports repository from ports.ubuntu.com and the Spreedbox specific deb.devices.struktur.de repository. Both repositories are signed and validated automatically by the Spreedbox.

## Manual update via SSH

The Spreedbox provides a SSH server which can be used to upgrade the Spreedbox software from the repositories. The default SSH user is name is `spreedbox` with password `spreedbox`.

The following commands work on Mac OS and Linux. For Windows please use a SSH client like [PuTTY](http://www.putty.org/). 

```bash
~$ ssh spreedbox@spreedbox
~$ sudo apt-get update 
~$ sudo apt-get -y dist-upgrade
```

This updates the software catalog and then applies all available upgrades. During upgrade you might be prompted to review configuration changes. If unsure and if you did not change configuration files directly, always pick the default answer.

### Cleaning up old packages

The Spreedbox has limited disk space on the system boot partition. Thus it is recommended to auto clean no longer needed packages after an update.

```bash
~$ sudo apt-get -y autoremove
```

### Reboot to activate all changes

After the upgrade has completed it is a good idea to reboot the Spreedbox with `sudo reboot` command so all changes are applied and become active.
