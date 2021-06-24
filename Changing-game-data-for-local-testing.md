## Introduction

An excellent technique for local testing is to change a game's state. The following technique only works when testing locally. It won't work on a cloud-hosted repo such as Heroku.

This technique is also terrific for locally reproduce a bug before sharing it. And you can even send a file of game’s current state as part of a bug report.

## Prerequisites
The example uses Linux, and I expect you to know how to use a text editor, and `grep`. Understanding how JSON works wouldn’t hurt either.

You’ll need your clone of the Git repository ready to run (via `node install` and `npm run build`)

## Example case

Somebody reported a bug that Giant Space Mirror wasn’t working with Space Station and the assocaited titanium space bonus. In order to recreate this, I will add those two cards to a player’s hand, and make sure the player has enough titanium.

I’m going to do this in five steps:

1. Switch from sqlite to the local filesystem database
2. Create a game
3. Halt the server
4. Edit the game
5. Restart the server

## Step 1: Switch from sqlite to the local filesystem database

You only need to do this once. And in fact, I recommend this for anyone doing local development -- it makes inspecting game state so much simpler.

The default database for local development is Sqlite. And while Sqlite is shockingly powerful, it falls a bit short for this kind of development workflow. The local database is a simple implementation of one file per game. It's inefficient, terrible for a production instance, but excellent for developers. [Read more about it here.](https://github.com/bafolts/terraforming-mars/wiki/Databases#localfilesystem).

One way this app is controlled is through a set of environment variables. Environment variables are specified in a file called `.env`, and you can read about it (here)[https://github.com/bafolts/terraforming-mars/wiki/dot-env]. 

* Edit the file `.env`, and add this entry:

```
LOCAL_FS_DB=on
```

And that’s it. Save the file. Now whenever the server starts, it will store files locally instead of in the sqlite database. Existing games in the sqlite database won't be accessible (unless you remove the `LOCAL_FS_DB` environment variable.)

## Step 2: Create the game

Go through the steps to create the game exactly as you like. Don't worry about whether it has the right corporation cards available for your test, you can fix those later. The important thing is to set it up the remaining configuration parameters.

Go as far as picking the initial hand. Pick whatever you want, because you're about to change it. (This is necessary simply because the game doesn't get saved until after you choose an initial hand.)

**Take careful note of the new game ID.**

### Step 3: Stop the server.

You have to take this step because the server keeps a lot of data in memory. Once you change data in Step 4, without stopping and restartingr the app, it won't recognize that the data has changed.

### Step 4: Edit the game.

Now, here’s the tricky part. You’re going to edit the following file relative to the repo’s root directory: db/files/<gameid>.json

--- draft below here ---

Now, this is the whole game as a readable file. And we are going to do three things:
Add Giant Space Mirror
Add Space Station
Give the player some titanium.
