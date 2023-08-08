This page contains the instruction on how to setup the local network for NesTrisChamps at Phoenix

## Setup

1. position and power on the GL-iNet Ax1800 router
    * Preferably, the router should be close to the broadcast station. Capture stations can be connected to the router via long ethernet cable.
1. connect a laptop to the router (LAN port) with an ethernet cable
1. On the connected computer, open a browser and load the URL [http://192.168.8.1](http://192.168.8.1). Login with known password
1. Connect the router to the wifi network provided by the venue (select network and enter wifi password)
1. connect the Raspberry Pi NTC server to the router with an ethernet cable, power it on.
1. Setup capture station 1, which will capture player 1 and player 2
    * connect that capture station to the router via ethernet cable
    * ensure there are 2 browser profiles (profile for `NTC Player 1`, and profile for `NTC Player 2`)
    * open 2 windows, one for each profile
    * In each window load the URL [http://nestrischamps.local/room/u/player1/producer?disable_half_height=1](http://nestrischamps.local/room/u/player1/producer?disable_half_height=1)
    * Select the appropriate capture device and calibrate
    * Select the appropriate webcam
1. Setup capture station 2, which will capture player 3 and player 4, connect that capture station to the router via ethernet cable
    * connect that capture station to the router via ethernet cable
    * ensure there are 2 browser profiles (profile for `NTC Player 3`, and profile for `NTC Player 4`)
    * open 2 windows, one for each profile
    * In each window load the URL [http://nestrischamps.local/room/u/player1/producer?disable_half_height=1](http://nestrischamps.local/room/u/player1/producer?disable_half_height=1)
    * Select the appropriate capture device and calibrate
    * Select the appropriate webcam
1. Setup the broadcast station
    * connect the broadcast station to the router via ethernet cable
    * in OBS create a browser source to the following URL [http://nestrischamps.local/view/ctwc23/PLAYER1?bg=0](http://nestrischamps.local/view/ctwc23/PLAYER1?bg=0)
    * open a browser window and load the room admin interface [http://nestrischamps.local/room/admin](http://nestrischamps.local/room/admin). Log in as player 1.


If a second broadcast station is needed, it will require a different room that can be administered independently from the first. To do that, we will use the room owned by player 2, with the following changes:
1. the capture computers intending to be connected to the second broadcast station need to load the URL [http://nestrischamps.local/room/u/player2/producer?disable_half_height=1](http://nestrischamps.local/room/u/player2/producer?disable_half_height=1)
2. The browser source in OBS will need to load the view URL [http://nestrischamps.local/view/ctwc23/PLAYER2?bg=0](http://nestrischamps.local/view/ctwc23/PLAYER2?bg=0)
3. a new admin room should be loaded, at the same admin URL [http://nestrischamps.local/room/admin](http://nestrischamps.local/room/admin), but by logging in as `player2`


## custom image for logos and avatars

On a computer connected to the router (either producer of broadcast), launch Cyberduck and connect to host `nestrischamps.local`, username `yobi`, password `ntc123`, navigate to folder `src > nestrischamps > public`, drop any png or jpeg file you want there (preferrably not too high resolution (500x500 would do).

The images dropped there can be used as images for the curtain logo or the player avatar by setting the url as the filename preceded by a `/`, like `/ctwc_logo.png`.

![image](https://github.com/timotheeg/nestrischamps/assets/935223/bd220de6-2977-4b81-b146-c52700901b5c)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/aafbb191-ced7-47a6-abe8-4edeafd4f1dc)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/1697c2d8-1a84-40c6-8313-189eea5e7dd3)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/36461d80-e0fc-4dd2-8d3d-43ec2d4adba8)
