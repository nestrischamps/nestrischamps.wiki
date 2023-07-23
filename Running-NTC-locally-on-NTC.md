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

