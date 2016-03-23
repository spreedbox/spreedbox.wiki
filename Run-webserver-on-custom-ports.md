By default the Spreedbox listens on ports 80/tcp for http and 443/tcp for https which in some cases might already be used for other services, so they need to be customized on the Spreedbox.

The Spreedbox is running [nginx](http://nginx.org) as webservice. To change the ports it is listening on, the file `/etc/nginx/sites-enabled/default` must be modified (either as as root or through `sudo`).

Further information about available parameters can be found in the [nginx documentation](http://nginx.org/en/docs/http/ngx_http_core_module.html#listen).

Make sure to reload the nginx configuration afterwards:

    $ sudo service nginx reload

In addition you will have to update the configuration of the Spreed plugin in `/etc/spreedme/owncloud/config.php`.

Set the variable `SPREED_WEBRTC_ORIGIN` to your hostname including the (new) port, e.g.

    const SPREED_WEBRTC_ORIGIN = 'https://my-spreedbox:8443';
