The Spreedbox is based on Ubuntu Linux 14.04 (trusty) with armhf architecture. It uses the upstream Ubuntu ports repository from ports.ubuntu.com and the Spreedbox specific deb.devices.struktur.de repository. Both repositories are signed and validated automatically by the Spreedbox.

## Manual update via SSH

The Spreedbox provides an SSH server which can be used to upgrade the Spreedbox software from the repositories. The default SSH user is name is `spreedbox` with password `spreedbox`.
If you can't connect to the Spreedbox via SSH, make sure to [enable SSH](https://github.com/spreedbox/spreedbox/wiki/FAQ#how-can-i-enabledisable-ssh-through-the-browser).

The following commands work on Mac OS and Linux. For Windows please use an SSH client like [PuTTY](http://www.putty.org/). 

```sh
$ ssh spreedbox@spreedbox
$ sudo apt-get update 
$ sudo apt-get -y dist-upgrade
```

This updates the software catalog and then applies all available upgrades. During upgrade you might be prompted to review configuration changes. If unsure and if you did not change configuration files directly, always pick the default answer.

Changes to `/etc/php*/fpm/pool.d/www.conf` and `/etc/php*/*/php.ini` are usually safe to overwrite as they get updated automatically with settings to improve performance for the Spreedbox.

### Reboot to activate all changes

After the upgrade has completed it is a good idea to reboot the Spreedbox with `sudo reboot` so all changes are applied and become active.
