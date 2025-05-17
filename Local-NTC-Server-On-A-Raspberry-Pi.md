Preparing a RaspBerry Pi NesTrisChamps server for local setup 

Instructions should work for mac, and possibly linux


1. Get a SD card (capacity >= 32GB)
2. Install Raspberry Pi OS by downloading the Raspberry Pi imager [here](https://www.raspberrypi.com/software/)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/ae027983-1016-4755-a68d-2d483a0fdf5e)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/1c63da12-19f7-4e87-825c-27d7b3e1d558)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/8e231591-acf9-4b55-a307-9a2eb996507c)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/33a1f77b-c15d-4ec5-92eb-7781caa4f830)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/389895bf-ff8c-440a-a2e0-fa7a5c840bfe)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/57d04e47-76b4-4509-9ac5-c4962608a0a1)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/3e035f7e-eb80-4763-9ee4-93862cb1a828)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/cb4106bd-f42b-4f40-bbba-000b80557b2d)

3. Configure RaspPi before burning the image to the SD card
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/d07309e1-76bb-4f07-aabe-5066e0f4cde0)
  * set `hostname` as `nestrischamps`
  * enable ssh with password authentication
  * set user as username:`yobi`, password:`ntc123`
  * don't configure wireless LAN, unless you are not using wired connection

![image](https://github.com/nestrischamps/nestrischamps/assets/935223/699bc459-a4dd-45b1-afe8-c83976b5b15e)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/f4fc6048-2625-4792-91d9-9e4f65bc1a60)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/35262c9b-1fef-4bba-a015-8b1135e0fc85)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/6acdcd46-8cf8-4e72-ab49-757d266f53ff)
![image](https://github.com/nestrischamps/nestrischamps/assets/935223/4f4550c1-1eda-4efd-871f-7347c56edce5)




4. Connect the Raspberry Pi to the router, make sure your computer is also connected to the router
5. Boot up the Raspberry Pi from the SD card
6. Open a terminal from your computer, and ssh into the raspberry Pi
```bash
ssh yobi@nestrischamps.local
```

7. set up NesTrisChamps on the server by executing the following commands
** IMPORTANT**: At the end of the script, copy the "fingerprint" presented, you will need it to launch OBS
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/nestrischamps/nestrischamps/main/setup/local_rpi/setup.sh)"
```

8. Test local server by loading [https://nestrischamps.local/](https://nestrischamps.local/)

9. Launch OBS at the command line by providing the server fingerprint
```bash 
OBS --ignore-certificate-errors-spki-list=FINGERPRINT
```
(replace `FINGERPRINT` by the value you got from the script)



