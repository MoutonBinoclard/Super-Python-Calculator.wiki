<p align="center">
  <img src="assets/spc_pc_gs.png" alt="SPC Logo" width="200"/>
</p>

## What is a round ?
This page is dedicated on how to get the rounds of a game. And load it in SPC. A round is a text file that contains the information for one game. In this file there are the following information:
- pID (it correspond to nothing, just when he joined)
- Player (The nickname of the player)
- PlayfabID (The ID of the player in playfab, unique for each player)
- SquadID (In squad it's the ID of the squad, in solo, the value is -1)
- TeamID (-1 except in special modes like Bwoking dead)
- Kills 
- Placement

With these information, the calculator can generate a leaderboard.


## Method 1 : Use the save_round.exe command

### Change the hotkey
To change the hotkey, launch settings_editor.exe and the hotkey, then save

### Save the round
At the end of the game, when one player is left (or one team), DON'T QUIT !!! Instead you need to press ctrl + hotkey chosen (the default one is ctrl + m).




## Method 2 : Using the in-game command

### Copy the round data from the game
In game, at the end, when one player is left (or one team), DON'T QUIT !!! Instead you need to enter this command in the chat :
```
/getplayers
```
If it worked, you should read something like this :
```
Player list copied to clipboard.
```

Now you need to paste this in a txt file. You can for instance open a notepad, do a little ctrl + v (paste) and save the file.  
WARNING : Be sure to save the file in the UTF-8 format, or you might make the data unusable

### Load the round in SPC
To include a round in the calculator, put the txt in the main folder of the calculator. Round will be processed in the alphabetical order. You may rename the round like, i don't know, ```01.txt, 02.txt, etc...```

WARNING, Don't use the SPC_ prefix, or the round will not be loaded