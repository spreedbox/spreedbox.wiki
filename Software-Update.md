# Software Update

The Spreedbox is based on Ubuntu Linux 14.04 (trusty) with armhf architecture. It uses the upstream Ubuntu ports repository from ports.ubuntu.com and the Spreedbox specific deb.devices.struktur.de repository. Both repositories are signed and validated automatically by the Spreedbox.

## Manual upgrade via SSH

The Spreedbox provides a SSH server which can be used to upgrade the Spreedbox software from the repositories. The default SSH user is named `spreedbox` with password `spreedbox`.

### Sign into the Spreedbox via SSH

```bash
~$ ssh spreedbox@spreedbox
spreedbox@spreedbox's password:
Welcome to the Spreedbox.

Last login: Thu Feb 11 17:44:18 2016
spreedbox@spreedbox:~$ 
```

### Update software lists and apply upgrade

```bash
spreedbox@spreedbox:~$ sudo apt-get update && sudo apt-get -y dist-upgrade
```



