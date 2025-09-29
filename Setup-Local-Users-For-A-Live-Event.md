# Context
When Using NesTrisChamps in competition, NTC provides from the admin page, the ability to set the player name and country, which are then displayed in the renderer.

Name and Country are just 2 attributes of the players however. Another when qualifiers are over is the player seed. And others yet can be the player PBs, playstyles, number of maxouts, interests, rivals, etc. Basically information which can be displayed in profile cards.

<img width="896" alt="image" src="https://github.com/user-attachments/assets/c6a56273-108e-4616-adbd-0ae942d14da2" />

Profile cards are computed and formatted from player data in NesTrisChamps database. Players can individually update their profiles via [NTC's settings page](https://nestrischamps.io/settings), but in a local tournament setting, operated by the organizational crew, players are not using their own accounts in NTC.

For local events therefore, NesTrisChamps provides a way to conveniently populate player data in the database, and then also the ability to select a player, such that the player information are automatically populated on selection. With that system, NTC operators don't need to stress over having to input the data multiple time, and have to remember the exact spelling of player names, aliases, or twitch profiles, or seed.

This guide is an explainer on how to set that up, prepare the player data into the Database, verifying everything looks good, and activate the auto-refresh.


# Approach

Player data to the NTC DB is driven from a google sheet that needs to be published as a public CSV link. NTC will load the spreadsheet on startup and populate the database, and can thereafter auto-refresh to fetch fresh content. With that mechanism, event operators can update the spreadsheet directly, and have the new data reflected within a few minutes at most. 

For NTC to be able to import the data, the spreadsheet needs to follow a strict format and order of columns. The burden is therefore for operator to:
1. collect player data ahead of the event
2. populate the spreadsheet
3. verify the look and feel of the cards for all players to ensure there is no ugly overflows
4. update the player seeds after the qualification

# How-To

## Prepping the spread sheet

Make a copy of [this spreadsheet](https://docs.google.com/spreadsheets/d/1IMLp8yAkqAZUWCFGE_gXwZx-sRjwyHDT3LFy0SdqjzA/edit?usp=sharing) into your own google account. 

The spreadsheet must retain its structure, with the columns and data type shown below:
1. ****Seed****: integer
1. **Display_name**: string max length 10
1. **Full_name**: longer name, to be displayed on top of the profile card
1. **Twitch**: twitch username (e.g. `gwafey` to match the url: `https://www.twitch.tv/gwafey`)
1. **Country Code**: 2-letters uppercase country codes matching [ISO-3166](https://en.wikipedia.org/wiki/List_of_ISO_3166_country_codes)
1. **State Code**: 2-letters state code (typically only for US)
1. **Age**: integer
1. **Profession**: string
1. **Achievements**: string
1. **Num of Maxouts**: integer
1. **Playstyle**: One of`roll|tap|das|hybrid`
1. **18 PB**: integer
1. **19 PB**: integer
1. **29 PB**: integer
1. **Rival**: string
1. **Interests1**: string
1. **Interests2**: string
1. **Interests3**: string
1. **Interests4**: string


## Publishing spreadsheet as public CSV

When the spreadsheet is ready, you need to publish as a public CSV URL to do that, follows the steps below:

<img width="896" alt="image" src="https://github.com/user-attachments/assets/7f6632f3-6e68-4caa-b591-1cb2ade2de3b" />
<br />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/60a8f626-654a-4531-959f-577e5a61971d" />
<br />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/8ccef17e-d109-4fa5-8e3a-b789bb2241d6" />
<br />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/ccdcaffe-5bf4-49ed-b4cb-82c770408640" />
<br />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/518ddc26-6a3e-42b0-a22e-8f3a6d99f540" />

Then copy the URL provided.

## Setting up NTC server

In the NTC server, edit the file `.env` which seats at the root of the server, and add the following 3 variables:

```bash
LOCAL_USERS_ALLOW_IMPORT=1
LOCAL_USERS_REFRESH=60
LOCAL_USERS_CSV_URL=<CSV_URL_GOES_HERE>
```

where
* `LOCAL_USERS_ALLOW_IMPORT=1` activates loading player data
* `LOCAL_USERS_REFRESH=60` indicates the sheet should be should be refreshed every 60 seconds to check for new content
* `LOCAL_USERS_CSV_URL` should be set to the URL you copied above

Once that is done, restart the NTC server. 

NTC will fetch the data and populate the database.

⚠️**WARNING**⚠️
On restart, the DB of existing users will be wiped clean.
⚠️**WARNING**⚠️



## Quality control on player cards

Because the font of the profile card is not monospaced, NTC cannot provide a "max number of characters allowed" for each data field.

The space the content will take is dependent of the content itself, and so should be verified manually. Thankfully, there is a simple procedure to do that.

### Initial setup

1. Open the renderer `ctwc23` for the player whom you are controlling the event with (e.g. `player1`), and lock the match display to `0` with `?match=0`
    `http://nestrischamps.local/view/ctwc23/PLAYER1?bg=2&match=0`
1. Have a user connected to the match room via the producer page
1. Open the admin page: http://nestrischamps.local/room/admin
1. In the admin page select the user for player 1
1. Check `Show Profile Card: Match 0`
1. Then follow these steps precisely:
    1. open the drop-down list for the player selection with your mouse
    1. select a player from the list with your mouse, and **DONT CLICK ANYTHING ELSE** => that will select the player, AND leave the drop-down list focused
    1. because the drop-down is focused, use the arrow-up and arrow-down keys **ON YOUR KEYBOARD** to select other players
    1. that will automatically refresh the profile card being shown to load the next player in the renderer
1. If a card for a player has text overflow, edit the text in the spreadsheet to reduce content
    * Note that google caches the published sheet for a while, so that, and the interval refresh in NTC, means the new edited content will only be available a few seconds / minutes later.
    * As a process, review multiple player cards sequentially, and make best-guess edits as needed
    * Wait a few minutes to allow refresh time, and then review the player cards again to verify they now look good

<img width="896" alt="image" src="https://github.com/user-attachments/assets/f32fa4c6-92c4-4cad-b39e-06eba81cac6b" />
<br />
<img width="896" alt="image" src="https://github.com/user-attachments/assets/fac52645-864c-4bff-9c28-143f83505e65" />


### Player seeds

After qualifications are complete, and players have received their seed, edit the google sheet to add the seed, and the data will be imported into the database as above.

