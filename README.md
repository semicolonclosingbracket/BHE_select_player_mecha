  # About the mod
  This project is a mod for the game BALDR HEART EXE, allowing to select other mecha as the player mecha.
  
  [A video of gameplay with Nagi as the player mecha.](https://www.youtube.com/watch?v=NUkSHRU5k0g)

  # (1) How to install
  Download the file **BALDR HEART EXE SelectMecha v1.2.exe**, copy it to the directory of the game, and launch the game by the .exe file.
  
  After launching, **enter the config menu and turn off the option of "ネットワークへの接続 (connection to Internet)"**, as the modified game might crush when connection to Internet has been turned on.
  
  <img src="./docimage/docimage1.png" width="500">

  # (2) Swift the player mecha
  To swift the player mecha, enter the practice interface, click the button of "装備変更 (changing equipment)" or press F2, a menu with the appearance of enemy selection will appear, **but its function is actually select the player mecha.**

  <img src="./docimage/docimage2.png" width="500">

  <img src="./docimage/docimage3.png" width="500">

  [A short video of swifting the player mecha.](https://github.com/semicolonclosingbracket/BHE_select_player_mecha/blob/main/docimage/2026-11-27%2017-14-45.mp4)
  
  To change the equipment of the player mecha, return to the main menu of Hell, click the button of "装備 (equipment)".
  
  <img src="./docimage/docimage4.png" width="500">

  # (3) Playing the Hell Replay records
  Since the player mecha is always Sou in the unmodified game, when playing the Hell Replay records, the game does not record which mecha the player had been selected during the recording. Instead, the game assumes the current player mecha is still the one used during the recording (as it is always Sou in the original game). Before playing a Replay record, the player mecha must already be swifted to the one used when the replay was recording.

  It is suggested to rename the Hell Replay record with the name of the player mecha or its pliot, like this picture:

  # (4) FEI
  The FEI function still can be used for non-Sou mecha, but **NEVER CLICK A BUTTON LINKED TO A WEAPON WITH EMPTY NAME.**
  
  <img src="./docimage/docimage9.png" width="500">
  
  <img src="./docimage/docimage10.png" width="500">

  Since other mecha cannot be selected as the player mecha in the unmodified game, the developers of the game did not properly mark the weapons of non-Sou mecha for FEI function.
  ## (4.1) 排熱 (release heat)
  **The weapon strengthening setting is shared between the weapon of different mecha with identical weapon number** (it can be understood as "sharing the same position of the same FEI girl"), so such a situation might happen: a Heat Charge weapon was already strengthened with "排熱 (release heat)", and the strengthening cannot be changed.
  
  <img src="./docimage/docimage12.png" width="500">

  To solve this problem, swift the player mecha to another one, which has a non-Heat-Charge weapon at that position, then change the "排熱 (release heat)" strengthening. For the example shown in the picture, the position is 鉄拳のヒトミ-3. Sou's weapon in that position is not a Heat charge weapon, so swifting to Sou is one possible way to reset the strengthening.
  
  <img src="./docimage/docimage13.png" width="500">

  ## (4.2) 炎熱 (heating)
  For some of Sou's multiple-HIT weapons, a mark limits the maximum increasing of the heat of the enemy from one weapon by the "炎熱 (heating)" strengthening function. However, this type of mark does not exist in non-Sou mecha, so one single multiple-HIT weapon might cause a great increasing of the heat of enemy, as shown in the picture. Since BALDR HEART EXE removed the function of increasing an enemy's heat when it is unfree and floating, I decided to leave the glitch to players.
  
  <img src="./docimage/docimage7.png" width="500">

  ## (4.3) Force Crush
  Sou's Force Crush weapons (and FEI weapon, but other mecha do not have them) cannot be strengthened, but this limit is based on their weapon number ("position of the weapon in FEI menu"). Other mecha's Force Crush weapons usually have diffrent weapon numbers, so they usually can be strengthened.
  
  This is also a glitch, and I personally do not recommand its usage. But I still left it to players.
  # (5) Others
  **Kou only has the weapons used by the enemy AI,** when selecting the placeholder of other weapons (the placeholders are named as "**未定**", meaning "undetermined"), the game immediately crushes. **DO NOT SELECT KOU AS THE PLAYER MECHA.**
  
  <img src="./docimage/docimage14.png" width="500">

  A few stages, like Stage 65 (群青のノイモーント防衛戦), force the player to control Sou instead of the player mecha selected. These stage do not change the player mecha, and cannot be accessed with other mecha without modification to the stage.
