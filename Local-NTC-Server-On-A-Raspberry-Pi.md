Preparing a RaspBerry Pi NesTrisChamps server for local setup 

Instructions should work for mac, and possibly linux


1. Get a 32GB SD card
2. Install Raspberry Pi OS by downloading the Raspberry Pi imager [here](https://www.raspberrypi.com/software/)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/9a597986-b1f6-42ac-8b86-9c8246efd11a)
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
![image](https://github.com/timotheeg/nestrischamps/assets/935223/d781f517-21b5-4a2a-b481-9a017161b087)
8. Write down the IP of the rPi, and set up address reservation for it.
![image](https://github.com/timotheeg/nestrischamps/assets/935223/139ac994-a0f1-4907-ab79-ceaaafc80b87)
9. Reboot the Raspberry Pi
10. Open a terminal from your computer, and ssh into the raspberry Pi
```bash
ssh yobi@nestrischamps.local
```
11. set up NesTrisChamps on the server by executing the following commands:
```bash
sudo apt update
sudo apt upgrade
sudo apt install git build-essential vim zsh  
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

sudo apt install postgresql
sudo su postgres
psql
CREATE USER nestrischamps with encrypted password 'nestrischamps';
CREATE DATABASE nestrischamps with owner=nestrischamps;
exit
psql -h localhost -U nestrischamps nestrischamps
# copy the setup sql and paste at the db prompt. https://github.com/timotheeg/nestrischamps/blob/main/setup/db.sql
exit # exits postgres
exit # exits su postgres

mkdir -p src
cd src
git clone https://github.com/timotheeg/nestrischamps.git
cd nestrischamps
mkdir -p logs
echo "DATABASE_URL=postgres://nestrischamps:nestrischamps@localhost:5432/nestrischamps?sslmode=disable" > .env

curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install nodejs
npm install
sudo npm install peer -g
```

12. Create service file for nestrischamps (`/etc/systemd/system/nestrischamps.service`) with following content
```
[Unit]
Description=NesTrisChamps Service
Requires=postgresql.service

[Service]
User=yobi
Type=simple
Environment="DATABASE_URL=postgres://nestrischamps:nestrischamps@localhost/nestrischamps?sslmode=disable"
Environment=FF_SAVE_GAME_FRAMES=0
WorkingDirectory=/home/yobi/src/nestrischamps
ExecStart=/usr/bin/node /home/yobi/src/nestrischamps/server.js
StandardOutput=file:/home/yobi/src/nestrischamps/logs/stdouterr.log
Restart=always

[Install]
WantedBy=multi-user.target
```
13. Create service file for peerjs (`/etc/systemd/system/peerjs.service`) with following content
```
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
```
14. edit the file `/public/views/constants.js` to set the peerjs connection details
```javascript
export const peerServerOptions = {
	host: 'nestrischamps.local',
	path: '/',
	port: 9000,
	secure: false,
};
```
15. activate the services:
```bash
sudo systemctl daemon-reload
sudo systemctl enable postgresql
sudo systemctl restart nestrischamps
sudo systemctl enable nestrischamps
sudo systemctl restart peerjs
sudo systemctl enable peerjs
sudo systemctl daemon-reload
```
16. reboot the raspberry pi
```bash
sudo shutdown -r now
```
17. test local server by loading [http://nestrischamps.local:5000/](http://nestrischamps.local:5000/)










