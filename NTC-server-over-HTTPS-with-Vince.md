Update NTC source
```bash
cd ~/src/nestrischamps
git fetch origin
git stash
git checkout local_https
git reset --hard origin/local_https
git stash pop
```

Update peerjs local server
```bash
cd ~/src/nestrischamps

gawk -i inplace '/\}/{f=0} !f; sub( /export const peerServerOptions = \{/, "  host: \047nestrischamps.local\047,\n  path: \047/\047,\n  port: 9000,\n  secure: false,"){print; f=1}' public/views/constants.js


sudo tee /etc/systemd/system/peerjs.service > /dev/null << EOF
[Unit]
Description=PeerJS Service

[Service]
User=yobi
Type=simple
ExecStart=/usr/bin/peerjs --port 9000 --key peerjs --path / 
StandardOutput=file:/home/yobi/src/nestrischamps/logs/peerjs.log
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl restart peerjs
sudo systemctl restart nestrischamps

sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 5080
```

Ensures IPtable rules are redirected properly:
```bash 
sudo apt install iptables-persistent

curl https://download.argon40.com/argon1.sh | bash
```



