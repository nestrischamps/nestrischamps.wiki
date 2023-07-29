First update 2023/07/23:

```bash
cd src/nestrischamps
git fetch origin
git checkout local_https

gawk -i inplace '/\}/{f=0} !f; sub( /export const peerServerOptions = \{/, "  host: \047nestrischamps.local\047,\n  path: \047/\047,\n  port: 9000,\n  secure: true,"){print; f=1}' public/views/constants.js


sudo tee /etc/systemd/system/peerjs.service > /dev/null << EOF
[Unit]
Description=PeerJS Service

[Service]
User=yobi
Type=simple
ExecStart=/usr/bin/peerjs --port 9000 --key peerjs --path / --sslkey /home/yobi/src/nestrischamps/key.pem --sslcert /home/yobi/src/nestrischamps/cert.pem
StandardOutput=file:/home/yobi/src/nestrischamps/logs/peerjs.log
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl restart peerjs
sudo systemctl restart nestrischamps
```

Second update 
```bash
cd src/nestrischamps
git fetch origin
git stash
git checkout local_https
git reset --hard origin/local_https
git stash pop
```

