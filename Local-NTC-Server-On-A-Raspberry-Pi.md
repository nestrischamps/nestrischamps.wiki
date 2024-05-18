Preparing a RaspBerry Pi NesTrisChamps server for local setup 

Instructions should work for mac, and possibly linux


1. Get a SD card (capacity >= 32GB)
2. Install Raspberry Pi OS by downloading the Raspberry Pi imager [here](https://www.raspberrypi.com/software/)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/9a597986-b1f6-42ac-8b86-9c8246efd11a)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/ce38295a-ad57-436b-824c-9727d52e96b4)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/05320459-10ee-43c4-b569-dd9a020ec8b0)
3. Configure RaspPi before burning the image to the SD card
![image](https://github.com/timotheeg/nestrischamps/assets/935223/46bc1d26-14d6-4575-80ce-d1ccbd698944)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/576df2ba-1f58-4a4b-8bce-8704d5514b7a)
  * set `hostname` as `nestrischamps`
  * enable ssh with password authentication
  * set user as username:`yobi`, password:`ntc123`
  * don't configure wireless LAN, unless you are not using wired connection

4. Connect the Raspberry Pi to the router, make sure your computer is also connected to the router
5. Boot up the Raspberry Pi from the SD card
6. Log in to your router admin page (typically by visiting [http://192.168.0.1](http://192.168.0.1))
7. (recommended) set up a local network address that will not conflict with the outer network (e.g. use `192.168.6.1`)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/697fb413-71c7-443c-a313-2d9315fa85fa)

8. Set up address reservation for it the Raspberry Pi (e.g. `192.168.6.12`)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/139ac994-a0f1-4907-ab79-ceaaafc80b87)

9. Reboot the Raspberry Pi

10. Open a terminal from your computer, and ssh into the raspberry Pi
```bash
ssh yobi@nestrischamps.local
```

11. set up NesTrisChamps on the server by executing the following commands to install ZSH. Note1: can take a long time.Note2: Select `yes` if/when prompted.
```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git build-essential vim zsh gawk postgresql iptables coturn
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

12. run install script
```bash
echo "CREATE USER nestrischamps with encrypted password 'nestrischamps'; CREATE DATABASE nestrischamps with owner=nestrischamps;" | sudo -u postgres psql

DB_URL="postgres://nestrischamps:nestrischamps@localhost:5432/nestrischamps?sslmode=disable"

mkdir -p src
cd src
git clone https://github.com/timotheeg/nestrischamps.git
cd nestrischamps
mkdir -p logs
git checkout main

cat setup/db.sql | psql "${DB_URL}"

sudo apt-get install -y ca-certificates curl gnupg
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg

NODE_MAJOR=20

echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list

sudo apt-get update
sudo apt install -y nodejs

npm install
sudo npm install peer -g

gawk -i inplace '/\};/{f=0} !f; sub( /export const peerServerOptions = \{/, "  host: \047nestrischamps.local\047,\n  path: \047/\047,\n  port: 9000,\n  secure: false,\n  config: {\n    iceServers: [\n      { url: \047stun:nestrischamps.local:3478\047 }\n    ]\n  }"){print; f=1}' public/views/constants.js

SESSION_SECRET=$(echo "console.log(require('ulid').ulid())" | node)
PORT=5080

tee .env > /dev/null << EOF
PORT=${PORT}
DATABASE_URL=${DB_URL}
SESSION_SECRET=${SESSION_SECRET}
FF_SAVE_GAME_FRAMES=1
EOF

sudo tee /etc/systemd/system/nestrischamps.service > /dev/null << EOF
[Unit]
Description=NesTrisChamps Service
Requires=postgresql.service

[Service]
User=yobi
Type=simple
WorkingDirectory=/home/yobi/src/nestrischamps
ExecStart=/usr/bin/node -r dotenv/config /home/yobi/src/nestrischamps/server.js
StandardOutput=file:/home/yobi/src/nestrischamps/logs/stdouterr.log
Restart=always

[Install]
WantedBy=multi-user.target
EOF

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

sudo tee /etc/systemd/system/coturn.service > /dev/null << EOF
[Unit]
Description=coTURN service
After=systemd-networkd-wait-online.service
Wants=systemd-networkd-wait-online.service

[Service]
User=yobi
Type=simple
ExecStart=/usr/bin/turnserver --log-file stdout
StandardOutput=file:/home/yobi/src/nestrischamps/logs/coturn.log
Restart=always

[Install]
WantedBy=multi-user.target
After=
EOF

sudo sed -i -E -e '/ExecStart/s/( --operational-state=routable)*$/ --operational-state=routable/' /lib/systemd/system/systemd-networkd-wait-online.service

sudo systemctl daemon-reload

sudo systemctl enable \
  systemd-networkd.service \
  systemd-networkd-wait-online.service \
  postgresql \
  nestrischamps \
  peerjs \
  coturn

sudo systemctl daemon-reload
sudo systemctl restart nestrischamps
sudo systemctl restart peerjs
sudo systemctl restart coturn

sudo iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port ${PORT}

sleep 5

echo iptables-persistent iptables-persistent/autosave_v4 boolean true | sudo debconf-set-selections
echo iptables-persistent iptables-persistent/autosave_v6 boolean false | sudo debconf-set-selections

sudo apt install -y iptables-persistent
```

13. Test local server by loading [http://nestrischamps.local/](http://nestrischamps.local/)
14. Add `nestrischamps.local` as trusted source in chrome by accessing the url:
`chrome://flags/#unsafely-treat-insecure-origin-as-secure`
and activating `Insecure origins treated as secure` like so:
![image](https://github.com/timotheeg/nestrischamps/assets/935223/2d730a21-c9b3-4288-b2b3-c9faf0597f27)
string top copy:
```
http://nestrischamps.local,http://nestrischamps.local:9000,http://nestrischamps.local:3478
```



