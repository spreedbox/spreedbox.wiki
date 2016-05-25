To support users which cannot establish peer-2-peer connections due to firewall restrictions or otherwise restricted networks, a TURN server is required to proxy realtime data through a public network. The Spreedbox Spreed WebRTC server can grant TURN credentials to users if a TURN server is added to the configuration.

## Spreed WebRTC configuration

The custom configuration file for Spreed WebRTC on the Spreedbox is found in `/etc/spreed/webrtc.conf`. That file is empty by default, so to add a TURN server which is using shared secret authentication run the following command.

```bash
cat <<EOF | sudo tee -a /etc/spreed/webrtc.conf
[app]
turnURIs = turn:<ip>:<port>?transport=udp turn:<ip>:<port>?transport=tcp
turnSecret = <static-auth-secret>
realm = <realm>
stunURIs =
EOF
```

Replace `<ip>:<port>` with the IP address and port of the TURN server you want to use. For best firewall compatibility, it is recommended that the TURN server supports both TCP and UDP and uses port `443`. 

Also replace `<static-auth-secret>` with whatever secret is configured at the TURN server.

And last, make sure that the TURN server uses the same `<realm>` as the Spreedbox. The default realm of the Spreedbox is `spreedbox`. Make sure it matches to the TURN server configuration.
