# About
An utility tool helping [Legion TD2](https://store.steampowered.com/app/469600/Legion_TD_2_Multiplayer_Tower_Defense/) players to optimize their in-game strategies based on the units available in their game. 

# Usage
Open the [fighter selection screen](http://127.0.0.1:8000) and select the fighters available to you.
Then you can either lookup the best fighters for you to utilize against each wave or find the best mercenaries to send during a specific wave.

## Commands
This app contains multiple commands used for refreshing item information, images, prices and price history.
Item data is loaded from the [oldschool wiki](https://oldschool.runescape.wiki/)

```shell
# Downloads game unit and waves data from the official Legion TD2 Api
bin/console app:download-game-data
```

# Requirements
- Php 8.1 (or higher)
- Composer
- 
- Legion TD2 API Key (available through [API portal](https://developer.legiontd2.com/))

# Installation
To run the project yourself, follow these steps


1. Clone (your fork of) the github repo
```shell
git clone git@github.com:PtrTn/legion-td2-app.git
```
2. Install php packages
```shell
cd legion-td2-app
composer install
```
3. Configure an API key in the `.env` file (or overwrite its details with a `.env.local` file)

4. Download game data
```shell
bin/console app:download-game-data
```
5. Run symfony server (or another webserver of your choice)
```shell
symfony server:start --no-tls -d
```
6. Open the [fighter selection screen](http://127.0.0.1:8000) and use the buttons below to find your best strategies