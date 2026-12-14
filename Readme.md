# About
An utility tool helping [Legion TD2](https://store.steampowered.com/app/469600/Legion_TD_2_Multiplayer_Tower_Defense/) players to optimize their in-game strategies based on the units they and their opponent have selected. 

# How to use
The application has 3 screens:
1. Fighter selection
2. Fighter advice for defense
3. Mercenary advice for offense

Each one of those is described on more detail below.

## Selection screen
The selection screen shows all fighters currently in-game and their respective evolutions. You can click on one or more to select them and proceed to get advice for either fighers or mercenaries using one of the buttons at the bottom.

![Selection screen](docs/images/selection.png)

## Fighter advice
The figher advice shows each wave and what selected units are strong against them. This allows the player to find out their weaknesses are possible flaws in their defense, allowing them to overspend on certain waves to prevent crashes on your weakest points.
The caluclations are done based on the wave and selected fighers attack and defense types. E.g. impact attacks are 20% less effective on swift armor types. A full list of counters can be found on the [legion td2 wiki](https://legiontd2.fandom.com/wiki/Attack_%26_Defense_Types?file=Attack_and_defense_types.png).

![Fighter advice screen](docs/images/fighter-advice.png)

## Mercenary advice
This screen shows the best possible mercenaries to send and when to send them. The advice is a combination of what mercenaries counter your opponents units and what waves they are naturally weaker against.  
To find out why certain units counter others, you can click 'Why?' to see their respective attack, defense based on armor and attack types. E.g. impact attacks are 20% less effective on swift armor types. A full list of counters can be found on the [legion td2 wiki](https://legiontd2.fandom.com/wiki/Attack_%26_Defense_Types?file=Attack_and_defense_types.png).

![Mercenary advice screen](docs/images/mercenary-advice.png)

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
