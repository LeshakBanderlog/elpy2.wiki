## Welcome to the "Elpy 2" wiki!

Elpy is a simple Lineage 2 bot prototype, written in python 3.


## Dependencies
* [PyAutoGui](https://github.com/asweigart/pyautogui)
* [Pillow](https://github.com/python-pillow/Pillow)
* [PyAutoIt](https://github.com/robertobernabe/pyautoit)
* [cv2](https://pypi.python.org/pypi/opencv-python)

## Starting bot
1. Install python 3 and dependencies listed above.
2. Run game in 1024x768(by default) borderless window.
3. Go to place where you want to farm mobs.
4. Run tlg.py to create target list if you need it.
5. Run run.py, activate game window and go drink your tea.

NOTE: Bot operates in !ACTIVE! window.

NOTE: Bot logic is contained in stand_alone_mode() and assist_mode() functions, second window logic in window() function. And logic configured for my test characters.