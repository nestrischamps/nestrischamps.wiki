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
9. go the admin page for your user http://nestrischamps.local:5000/room/admin, you can now select a user in the secondary drop down.






export an env var DATABASE_URL to your local DB, could be as short as: 
export DATABASE_URL=postgres://localhost:5432/nestrischamps


run the following command from the root of the NTC project
node scripts/insert_local_users.js user_csv_file.csv


This will create new users in the DB to match your IRL attendance list.

Now if you visit the admin page, you can see a new drop down under the usual player selection drop downs. That selects one of the user to autofills the name, avatar, country; and if you show the profile cards, it will show the data from that user too!

So basically, the top drop down selects the player from whom you accept the game data stream and video stream, and the second drop down select the person the data stream is playing on behalf of.

With that you don't need to retype all the player data when users take a seat at the gaming session, and you can show the profile card without having to edit the player1/player2 data in the DB.

If unexpected people show up at your event, no problem, add them to the spreadsheet, download as csv, and run the same script again. it will reset the added players and add all the players all over again . 
⚠️ Warning on the above though: running the script deletes all game records from the local DB!!