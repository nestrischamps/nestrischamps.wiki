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

4. Boot up the Raspberry Pi from the SD card
5. Connect the Raspberry Pi to the router, make sure your computer is also connected to the router
5. Open a terminal from your computer, and ssh into the raspberry Pi
```
ssh yobi@nestrischamps.local
```bash
6. set up NesTrisChamps on the server by executing the following commands:
```bash
sudo apt update
sudo apt upgrade
sudo apt install git zsh 
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install build-essential nodejs postgresql

sudo su postgres
psql
CREATE DATABASE nestrischamps;
exit
psql nestrischamps
# copy the setup sql and paste at the db prompt
exit # exits postgres
exit # exits su postgres

mkdir -p src
cd src
git clone https://github.com/timotheeg/nestrischamps.git
cd nestrischamps
echo "DATABASE_URL=postgres://localhost:5432/nestrischamps" > .env
npm install
sudo npm install peer -g
```
7. Create service file for nestrischamps (``)
8. Create service file for peerjs (``)
9. In the router, set a static IP to the PI by MAC address
10. edit the file `/public/views/constants.js` to set the peerjs connection details
```javascript
export const peerServerOptions = {
	host: '<YOUR_RPI_IP_ADDRESS>',
	path: '/',
	port: 9000,
	secure: false,
};
```









