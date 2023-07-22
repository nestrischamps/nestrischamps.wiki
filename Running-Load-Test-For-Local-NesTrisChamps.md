1. Install a fresh local NTC server (follow [this guide](https://github.com/timotheeg/nestrischamps/wiki/Local-NTC-Server-On-A-Raspberry-Pi) to install on a raspberry PI)
2. Open 4 independent windows each loading the `battleroyale` layout with the following 4 URLs:
* http://nestrischamps.local:5000/view/battleroyale/PLAYER1
* http://nestrischamps.local:5000/view/battleroyale/PLAYER2
* http://nestrischamps.local:5000/view/battleroyale/PLAYER3
* http://nestrischamps.local:5000/view/battleroyale/PLAYER4
3. ssh into the NesTrisChamps server
```bash
ssh yobi@nestrischamps.local
```
4. enter these commands:
```bash
cd src/nestrischamps/scripts
source ../.env
export DATABASE_URL
export IP=$(/sbin/ifconfig eth0 | grep 'inet 192' | awk '{print $2}')
node load_test_ntc_server.js ${IP}:5000 
```
The load test will run on the server itself, note that if you have installed NesTrisChamps somewhere else on the network, you can run the load test from there.

You should see the 4 window receiving game data from 32 concurrent players.
![image](https://github.com/timotheeg/nestrischamps/assets/935223/255a8938-7d49-4feb-ae72-f8a0a924689f)


