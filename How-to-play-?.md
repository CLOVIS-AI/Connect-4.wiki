# How to play

This is a text-based game : you play by using your keyboard only. You can type text or numbers, the game will tell you if you input incorrect things.

In the menus, you type the number in front of the option you'd like.

When the game has began, you will be prompted by the line **"It's [your name]'s turn. Where do you want to play ?"**. You can then simply type the number of the column you want to play in (going from 1 to 9, displayed at the top and the bottom of the board), then hit "enter".

# Rules

## Reminder of the regular rules

The rules are (almost) the same as in the real connect-4 game : if you align 4 of your symbols (either vertically, horizontally, or diagonnally in both directions), you win a point

## The new rule

Unlike regular connect-4, the game won't end there : instead, you win a point, and the 4 coins disappear, letting the coins on top fall.

I find this part of the game much more interesting, as it permits to make strategical moves, like using the disappearance of coins to align yours, placed on top. In case of an opponent a lot better than you, this can also help you, as it disavantages him/her/it.

This part of the gameplay is not togglable yet, maybe it will if I do a new update.

A player wins by reaching the game length limit (by default 3 points, you can change it in the **general menu > 4 - Length of the game**).

# Creating a game

I think the User Interface makes it obvious, but just in case I'm going to explain how to initialize a game (in both standard and tournament mode).

## Standard mode (1v1)

Launch the game. The default settings are:
* Three points to get a win
* Both players are humans
If you do not want to change these settings, you can skip the next two sections directly to **Beginning the game**.

### Setting up the players

Go in the **general menu**, then **2 - players**. Choose the player you want to modify.
* **1 - AI** If you want this player to be a bot. Displays a list of the bots (in the current version there's only a "random" bot. I will soon make an article on how to create your own).
* **2 - Player** If you want this player to be a human.

### Changing the max points

You want your games to last longer than three points ? From the **general menu**, go to **4 - length of the game**, then choose how many points you want (between 1 and 9).

### Beginning the game

From the **general menu**, choose **1 - play**.

The game will begin, and will prompt you if you need to play (bot are not prompted). You can then choose the column where you want to play.