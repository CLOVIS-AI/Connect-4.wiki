How do bots work ? How do I create a bot ?

Well, this is the good place for this questions (also, this page will contain code).

# Bot rules

These are not enforced rules, because I created this project before learning OOP in Python, therefore I do not even know if you can use private object variables. So, _technically_, any bot can modify the actual code and cheat. But let's say you won't do it, because that's not nice.
* Bots do not have the right to modify any variable of the game.
* Bots only have the right to call their own functions, or the functions beginning by "API_" (which are discribed later on this page).
* Bots' functions or global variables must begin, by convention, by <name>Bot_<function>. (Exemple for the bot "random": `def randomBot_play():`).

# How do bots send data to the game ?

## General informations about the bot

The bot should define a function `infos`, giving infos about the bot:

    def <name>Bot_infos():
      return ["your name", "your creator", <do you allow for multiple instances ?>]

Exemple for "random":

    def randomBot_infos():
      return ["random", "CLOVIS", True]

**Note.** In the current version, wether your bot allows for multiple instances or not is ignored, so always create your bots so that they can work for multiple players.

## Where to play

The bot needs to tell the game where to play. This is why the bot must have a `play` function:

    def <name>Bot_play(player):
      //play logic
      return <where to play, as an integer between 0 and the board width>

`player` is the ID of the bot (1 if player 1, 2 if player 2). This is needed to tell the API which player you are.

Exemple for "random":

   def randomBot_play(player):
     return random.randrange(0, API_getBoardWidth())

## API Functions

Your bot probably needs to know how the game is doing ? Here I will explain the tools you have to do this.

### Get the board size

You can use these two functions to know the board height and width (hardcoded to 9*9, but just in case it changes one day)

    API_getBoardHeight()
    API_getBoardWidth()

### Get the content of the board

To know the content of the board. You can either ask for a specific location:

    API_getStateAt(player, x, y)

* `player` is your player ID (provided by the game in your `play` function).
* `x` and `y` are where you want to play.

This function returns:
* "error" if either `x` or `y` is out of bounds,
* "you" if one of your coins is in the location you asked for,
* "other" if one of the other player's coins is in the location you asked for,
* "none" if this location is empty.

If you want to know a full colum instead of just a tile, you can use `API_getColum(player, x)` which is just a shortcut; here is the code behind it:

    def API_getColumn(player, x):
      t = []
      for i in range(API_getBoardHeight):
        t.append(API_getStateAt(player, x, i))
      return t

### Get the length of the game

You can use:

    API_getLength()

Returns the length as an integer.

### Get the score of the players

You can use:

    API_getScores(player)

It will return your score and your opponent's, in this order. How it works:

    def API_getScores(player):
      if player == 1:
        return play1_score, play2_score
      else:
        return play2_score, play1_score

# Your turn !

If you read through all of this, please create your own bots and send them to me ! The bests ones will be added to the repo.