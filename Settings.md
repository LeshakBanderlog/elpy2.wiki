All configuration take place in settings.py file.

### LOGIC
* NAME = 'over'/'summoner'

Switches bot logic.
* WINDOW = 'over'/'summoner'/'none'

Switches second window logic or disable it. Second window handled through L2 Remote Control (or same) tool.
* ASSIST = True/False

Toggles 'assist mode'. In that mode bot will assist another player(through '/assist PlayerName' ingame macros).
* ACP = True/False

Toggles ACP function. That function continuously monitor player HP and use some stuff if HP lower than 40%.
* TARGET_LIST = True/False

Toggles target list. To add targets to list use tlg.py. It generate templates with mob names in /img directory.
To delete target from list just delete it's template.
* PICKS = 10 

Number of attempts to pick up loot.
* TURN = 'key'/'click'

Turn function mode. Turn camera through mouse click or arrow key.
* BUFF_TIME = 5

Amount of time needed for buff macros.
* STOP = (1500, 768)

Stops bot if mouse cursor is behind this coordinates. 

### KEYBINDINGS
[Key list](https://pyautogui.readthedocs.io/en/latest/keyboard.html#keyboard-keys)
* KEY_MAIN_SKILL = ''

Main attack skill.
* KEY_SECOND_SKILL = ''

Second attack skill.
* KEY_VAMP_SKILL = ''

Skill with life drain effect or third attack skill.
*KEY_BUFF = ''

Key for buff macros.
* KEY_ATTACK = ''

Key for /attack action.
* KEY_ASSIST = ''

Key for /assist macros.
* KEY_FOLLOW = ''

Key for /follow macros.
* KEY_NEXT_TARGET = ''

Key for /nexttarget action.
* KEY_PICK = ''

Key for /pick action.
* KEY_SIT = ''

Key for /SitStand action.
* KEY_SHOTS = ''

Key for action slot with shots. 
*KEY_POTS = ''

Key for action slot with healing potions.

* WIN_KEY_ASSIST = ''

Key for /assist macros at second window(i use numpad keys).
* WIN_KEY_FOLLOW = ''

Key for /follow macros at second window.
*WIN_KEY_SIT = ''

Key for /SitStand action at second window.
* WIN_KEY_ATTACK = ''

Key for /attack action at second window.
* WIN_KEY_MAIN_SKILL = ''

Main attack skill at second window.
* WIN_KEY_SECOND_SKILL = ''

Second attack skill at second window.
* WIN_KEY_VAMP_SKILL = ''

Skill with life drain effect or third attack skill at second window.
* WIN_KEY_SHOTS = ''

Key for action slot with shots at second window.
* WIN_KEY_POTS = ''

Key for action slot with healing potions at second window.

# TELEMETRY
Configuration for computer vision. Describes ingame UI elements positions and colors on screen.
