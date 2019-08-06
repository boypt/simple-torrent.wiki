The quick install script let you install `Simple Torrent` with oneline commnad, but it didn't provide proper security. Thus additional setps are required after **Proof-of-Working**.

```bash
bash <(wget -qO- https://raw.githubusercontent.com/boypt/simple-torrent/master/scripts/quickinstall.sh)
```

The script install a systemd unit as `/etc/systemd/system/cloud-torrent.service`:

```
[Unit]
Description=Cloud torrent download manager
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=~
ExecStart=/usr/local/bin/cloud-torrent -a 'user:ctorrent' -c ./cloud-torrent.json --host 0.0.0.0 --port 3000
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
* `user:ctorrent` is the default basic authentication in the form of username:password, CHANGE it.
* `User=root` let the program running under root, this maybe a security breach, CHANGE it.
* Now your username and password are transmitting in HTTP plain text (base64 encoded), consider using https, or a frontend web server, eg: Caddy/Nginx. See:[Behind WebServer (reverse proxying)](https://github.com/boypt/simple-torrent/wiki/ReverseProxy)
* After editing the unit file, run `systemctl daemon-reload` then `systemctl restart cloud-torrent`.