## Context
When Using NesTrisChamps in competition, NTC provides from the admin page, the ability to set the player name and country, which are then displayed in the renderer.

Name and Country are just 2 attributes of the players however. Another when qualifiers are over is the player seed. And others yet can be the player PBs, playstyles, number of maxouts, interests, rivals, etc. Basically information which can be displayed in profile cards.

<img width="1694" height="1078" alt="image" src="https://github.com/user-attachments/assets/c6a56273-108e-4616-adbd-0ae942d14da2" />

For local events, NesTrisChamps provides a way to select a player, so the player information are automatically populated on selection, and so the NTC operators don't need to remember the seed, or stress over the exact spelling of player names, aliases, or twitch profiles.

This guide is an explainer on how to set that up, prepare the player data into the Database, verifying everything looks good, and activate the auto-refresh.

## How-To

1. Download the latest code from the repo
2. Make a copy of this spreadsheet: https://docs.google.com/spreadsheets/d/13ylAk77UR_5V3zyVxpAlYFiHtouKiIoQu9DVOcyTibM/edit#gid=0
3. fill it with the users who are attending your IRL event. They don't need to have a twitch login, you can leave that blank. dob is nice to have to display the age
4. Prepare the spreadsheet for CSV export, and copy the csv url
![image](https://github.com/timotheeg/nestrischamps/assets/935223/adb7d00f-682e-4980-99ed-fb71635497aa)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/84e4d035-34fe-45ab-abc3-88a02e35d776)

5. Open a terminal and ssh into the NesTrisChamps server, navigate to nestrischamps's script folder:
```bash
ssh yobi@nestrischamps.local
cd src/nestrischamps/scripts
```
6. set up the DB URL
```bash
source ../.env
export DATABASE_URL
```
7. download the csv file
```bash
curl -L CSV_URL > users.csv
```
8. run the user script to populate all the users
```bash
node insert_local_users.js users.csv 
```
9. go the admin page for your user http://nestrischamps.local:5000/room/admin, you can now select a user in the secondary drop down. Selecting a user will populate the name, country, avatar, and set up the profile card
![image](https://github.com/timotheeg/nestrischamps/assets/935223/fb4dc0e7-8ff2-49ac-aeaf-be311a503886)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/9709f1d1-6f84-4cf2-93f2-11ffd026dcf5)
![image](https://github.com/timotheeg/nestrischamps/assets/935223/af6e9860-0b14-4506-8a10-03868920d02a)






