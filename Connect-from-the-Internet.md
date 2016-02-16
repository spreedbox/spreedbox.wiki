For the Spreedbox to be reachable from the Internet, a public hostname is
required. If you have a static IP address, you can register a domain and have
it point to your IP. Otherwise a dynamic DNS provider can be used to register
a subdomain that gets updated to resolve to the the currently active IP.

Some routers support dynamic DNS providers natively, see the documentation or
web interface of your Internet router to set this up. The Spreedbox can also do 
this directly. Follow the [Dynamic DNS Howto for Ubuntu](https://help.ubuntu.com/community/DynamicDNS)
to set this up.

## Setup port forwarding

If the Spreedbox is not connected directly to the Internet, the router and/or
firewall must be configured to forward ports `80` (http) and `443` (https) to the
internal IP of the Spreedbox.

## Trusted domains configuration

For security reasons, the Spreedbox validates the request to be addressed to a
"trusted" domain. Internal hostnames are trusted automatically, all external
hostname(s) must be added to the file `/etc/owncloud/additional_trusted_domains.conf`.
Enter one hostname per line, all blank lines and lines starting with # are
ignored.

Run `spreedbox-update-trusted-domains` every time after you have changed and saved 
the `/etc/owncloud/additional_trusted_domains.conf` file.

You should now be able to access your Spreedbox from the Internet. To get rid
of the certificate warning in the browser, you should [[generate a "Let's Encrypt" certificate]].