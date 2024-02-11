1. Install a fresh local NTC server (follow [this guide](https://github.com/timotheeg/nestrischamps/wiki/Local-NTC-Server-On-A-Raspberry-Pi) to install on a raspberry PI)
2. Open 4 independent windows each loading the `battleroyale` layout with the following 4 URLs:
* http://nestrischamps.local/view/battleroyale/PLAYER1?bg=0
* http://nestrischamps.local/view/battleroyale/PLAYER2?bg=0
* http://nestrischamps.local/view/battleroyale/PLAYER3?bg=0
* http://nestrischamps.local/view/battleroyale/PLAYER4?bg=0
3. On an other computer on the same network (preferably linux or OSX), checkout the nestrischamps source code from github, and install `nodejs` and run `npm install`
4. At a terminal, enter the scripts folder commands:
```bash
cd scripts
```
5. Run this command to start the load test:
```bash
node --dns-result-order=ipv4first load_test_ntc_server.js nestrischamps.local
```

You should see the 4 window receiving game data from 32 concurrent players.
![image](https://github.com/timotheeg/nestrischamps/assets/935223/255a8938-7d49-4feb-ae72-f8a0a924689f)

5. IN another terminal, ssh into the Raspberry Pi
```bash
ssh yobi@nestrischamps.local
```
6. run `htop` to monitor the server load.
![image](https://github.com/timotheeg/nestrischamps/assets/935223/26d87963-8b30-4546-bbbb-0c759648a319)
7. You can also run the following commands to read the temperature of the GPU and the CPU:
```bash
vcgencmd measure_temp # measures GPU temp
cat /sys/class/thermal/thermal_zone0/temp # shows CPU temp in milli-degrees
```
Testing on a Raspberry Pi 3B v1.2, after 4 hours of test, I could see the output of these 2 commands to be:
```bash
temp=49.9'C
50464
```
These temperature for the GPU and PCU are acceptable for a consistent level of performance. The rPi had passive cooling heat syncs in place.
