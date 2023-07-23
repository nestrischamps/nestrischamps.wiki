1. install [iterm2](https://iterm2.com/)
2. install [homebrew](https://brew.sh/) by running this:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
3. install requirements
```bash
brew update
brew install nvm zsh vim git postgres gawk
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
nvm install 18.17
npm install -g peer
```
4. install nestrischamps
```bash
mkdir -p src
cd src
git clone https://github.com/timotheeg/nestrischamps.git
cd nestrischamps
mkdir -p logs
npm install

gawk -i inplace '/\}/{f=0} !f; sub( /export const peerServerOptions = \{/, "  host: \047localhost\047,\n  path: \047/\047,\n  port: 9000,\n  secure: false,"){print; f=1}' public/views/constants.js
```
5. setup the local database
```bash
DB_URL="postgres://nestrischamps:nestrischamps@localhost:5432/nestrischamps?sslmode=disable"
echo "DATABASE_URL=${DB_URL}" > .env
echo "CREATE USER nestrischamps with encrypted password 'nestrischamps'; CREATE DATABASE nestrischamps with owner=nestrischamps;" | psql postgres
curl -q "https://raw.githubusercontent.com/timotheeg/nestrischamps/main/setup/db.sql" | psql "${DB_URL}"
```
6. Load the url [chrome://flags](chrome://flags) in chrome
7 locate the setting `Insecure origins treated as secure`, enable it and set the following content into it:
```
http://localhost:5000,http://localhost:9000,http://nestrischamps.local:5000,http://nestrischamps.local:9000
```
![image](https://github.com/timotheeg/nestrischamps/assets/935223/065e0991-e000-416b-bbee-d973f8671849)
let chrome restart
8. open a competition view for player 1 [http://localhost:5000/view/ctwc23/PLAYER1](http://localhost:5000/view/ctwc23/PLAYER1). **Make sure you click in the page after it is loaded!** (that is to activate media playback)
9. In a separate chrome window load the producer [http://localhost:5000/room/u/player1/producer](http://localhost:5000/room/u/player1/producer). Log in as player 1, start the calibration.
10. In a separate chrome window, load the admin page [http://localhost:5000/room/admin](http://localhost:5000/room/admin). 

To understand how the configuration works, see this doc:
![](https://nestrischamps.io/docs/architecture_2_players.png)


