# Scripts

[ankhbot.mrc](../blob/master/ankhbot.mrc)  
Required script for any of the other scripts to work with AnkhBot.  Be sure to re-load the script if you change any of the variables in the "ON:LOAD" events at the beginning of the script.  

## Word Scramble  

[scramble.mrc](../blob/master/scramble.mrc)  
Edit the variables at the beginning of the script before you load the script.  Otherwise, you will have to un-load and re-load the script for the changes to take effect.  

The game is a TWO player word guessing game, where the bot will rearrange the letters of a five-letter word and whisper the scrambled word to the two players that have agreed to play against each other. The first player to successfully whisper the correct unscrambled word back to the bot will win the game as well as the amount of points that were agreed upon from the other player.

Command List:

**!scram on** = Mod Only. This command will enable the game in your channel.  
**!scram off** = Mod Only. This command will disable the game in your channel.  
**!scram** = This command will give an info message about how to play the game as well as additional commands.  
**!scram #** = Example: !scram 100. This is for a user to start the game as player 1 with X amount of their points on the line. The bot will start a 90 second timer to wait for a second player to join.  
**!scram # username** = Example: !scram 100 blasman. This command is for a user to start the game as player 1, but only the username at the end of the command will be able to join the game as player 2.  
**!scram accept** = When there is a player 1 waiting for a player 2, this command will join the game as player 2.  
**!scramstats** = This command will tell a user their overall win/loss record for the game, as well as their fastest time to win the game.  
**!scramstats username** = This command will tell a user their win/loss record against the username in the command.  
**!scramtop** = This command will list the top 5 players with the most wins, as well as the 5 fastest times to win the game.  

## Classic Slot Machine  

[slots.classic.mrc](../blob/master/slots.classic.mrc)  
Edit the variables at the beginning of the script before you load the script.  Otherwise, you will have to un-load and re-load the script for the changes to take effect.  

Once you have the variables properly set up, type **!slot on** and **!slot off** to turn the game on and off in your channel.  Type **!slot #** to play the game. (example: **!slot 100**)

It's also worth noting that I ran the script through a 1,000,000 times loop to get an idea of the overall odds of winning and losing. The variance was less than 0.1% in favor of the user. It only seems like the users win a lot simply because it's very easy to win 1x, 2x, and even 5x. However, it is very rare to get any of the other combinations of symbols.  

## !hosts Command  

[hosts.mrc](../blob/master/hosts.mrc)  
Read the info in the script, and use your own Twitch User ID.  This is a simple **!hosts** command that will list everyone who is currently hosting your channel, in alphabetical order.  
