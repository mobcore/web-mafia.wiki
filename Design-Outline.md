This page will describe all you need to know about the project. Note that everything in this page is subject to change and upgrade.

1. [Overview of the Game](#overview-of-the-game)
1. [Website Layout](#website-layout)
1. [Tools and Frameworks](#tools-and-framework)
1. [User Experience](#user-experience)
1. [Functionality](#functionality)

# Overview of the Game

The web mafia is based off the [mafia party game](https://en.wikipedia.org/wiki/Mafia_(party_game)). This game will be described using 6 states:
- Start Game
- Day Time
- Lynch
- Night Time
- Daily News
- End Game. 

## Start Game

There are primarily 3 teams: town, neutral, and mafia. Town and neutral does not know anybody's roles. Mafia gets to know who is in the mafia. Each team has a number of roles with various night action abilities. To read more about roles scroll down to the roles section of [this site](http://sc2mafia.wikia.com/wiki/StarCraft_II_Mafia_Wiki). When the game begins each player is given a role. The algorithm for assigning roles is to be determined.

## Day Time

Day time is when players get to discuss and talk to each other about events that happen. Since the town doesn't know who is in the mafia, this is when they try to discuss and find who are the mafia members. The mafia disguises themselves to deceive the town. It is also the time where all players can make a vote for lynch.

## Lynch

At the end of the day, the game engine will tally up the votes and lynch the person with the most votes. Once the player is lynched they are considered 'dead' and will no longer be able to communicate with others in the game. Dying also reveals to everyone their role and a last will that is pre-written before the 'death' of a player. The algorithm for tallying votes and tie breaker votes is to be determined.

## Night Time

Night time is where players perform their actions. A player may perform their action if they have one. A few examples are:

- Godfather (mafia) gets to shoot one and 'kill' that person.
- Doctor (town) gets to heal one person and prevent that person from dying that night.
- Serial Killer (neutral) gets to 'kill' one person.

## Daily News

The daily news displays everyone that died that night as well as their last will. Town uses this information to determine who is in the mafia.

## End Game

Town wins when mafia has been wiped out. Mafia wins when town has been wiped out. Neutrals have different win conditions stated in their role description.

# Website Layout

The website has three basic views:

- Login
- Lobby
- Gameroom

## Login

Login is where people can create an account and sign in to our website.

## Lobby

Lobby will be where all the game rooms and active game rooms will be displayed. This is also the place to create, join, delete, a game room.

## Gameroom

Game room is where the game happens. The game room moderator can start the game with all the players that joined the game room. 

# Tools and Framework

The MEAN stack (mongodb, express, angular, nodejs). The lobby and game room should use angular to make single page applications.

[travis-ci](https://travis-ci.org/) for continuous integration.

[Mocha](http://mochajs.org/) for testing.

[Stylus](https://learnboost.github.io/stylus/) or [Less](http://lesscss.org/) for CSS. To be determined.

[Handlebars](http://handlebarsjs.com/) for semantic templates.

[Gitter](https://gitter.im/) Gitter for our chatroom.

[Docker](https://www.docker.com/) and [Gulp](http://gulpjs.com/). Unfortunately I don't know much about these two yet.

[Jshint](http://jshint.com/). I don't know much about this either.

For the full list of npm and bower packages used for this web application visit [NPM and Bower Packages Used](https://github.com/mobcore/web-mafia/wiki/NPM-Packages-Used).

# User Experience

We have nothing at the moment for user interface and user experience even if you checkout our [user experience](https://github.com/mobcore/web-mafia/wiki/User-Experience) page.

# Functionality

This is a list of some of the functionalities that the web application should have.

- A chat room in the game room and also a mafia chat room exclusive to the mafia members.
- Players should be able to see who they vote for lynch, their night action target, last will, and be able to update each field.
- Players should be able to see but not update the player list, the alive list, their role, and a table for 'dead' players containing information on the player name, role, and last will.
- Logs all the actions a players makes in the game (ie. votes, night actions) and also logs lynch results and night time action results.
- Creates an auto generated story for all the players that died that night making the game more interesting.

