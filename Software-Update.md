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

### GPG error while updating

Some older images were shipped with an package signing key that could expire depending on when the last upgrade had run, resulting in an error while trying to update package lists:
```sh
$ sudo apt-get update
Get:1 http://deb.devices.struktur.de trusty InRelease [3042 B]
...
Reading package lists... Done
W: GPG error: http://deb.devices.struktur.de trusty InRelease: The following signatures were invalid: KEYEXPIRED 1510756064
```

While trying to install the updated packages, an error about missing verification is shown:
```sh
$ sudo apt-get -y dist-upgrade
Reading package lists... Done
Building dependency tree       
Reading state information... Done
Calculating upgrade... Done
The following packages will be upgraded:
...
WARNING: The following packages cannot be authenticated!
  ...
```

To solve this error, the key must be manually upgraded by fetching it from a keyserver:
```sh
$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys C575C565
...
gpg: requesting key C575C565 from hkp server keyserver.ubuntu.com
gpg: key C575C565: "struktur AG Archive Signing Key (2015) <archive-signing@struktur.de>" 1 new signature
gpg: Total number processed: 1
gpg:         new signatures: 1
```

Afterwards packages can be updated normally. Package signing keys will be published through regular package updates in the future to prevent problems like this from happening again.