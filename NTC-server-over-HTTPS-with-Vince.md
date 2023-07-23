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

export DB_URL="postgres://nestrischamps:nestrischamps@localhost:5432/nestrischamps?sslmode=disable"
export SESSION_SECRET=$(echo "console.log(require('ulid').ulid())" | node)

sudo tee /etc/systemd/system/nestrischamps.service > /dev/null << EOF
[Unit]
Description=NesTrisChamps Service
Requires=postgresql.service

[Service]
User=yobi
Type=simple
Environment="DATABASE_URL=${DB_URL}"
Environment=SESSION_SECRET=${SESSION_SECRET}
Environment=FF_SAVE_GAME_FRAMES=0
WorkingDirectory=/home/yobi/src/nestrischamps
ExecStart=/usr/bin/node /home/yobi/src/nestrischamps/server.js
StandardOutput=file:/home/yobi/src/nestrischamps/logs/stdouterr.log
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl restart nestrischamps

sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 5080
sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 443 -j REDIRECT --to-port 5443
```

