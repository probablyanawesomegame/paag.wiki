****One-time setup
================
1. Install [Python 3](https://www.python.org/downloads/). During the installation dialogue, be sure to check the "Add Python 3.x to PATH" check box.
2. In your terminal, run `pip3 install GitPython`.
3. Install [Git](https://git-scm.com/download/win). During the installation dialogue, be sure to select the "Use Git from the Windows Command Prompt" option when given three choices. Other default options are fine.
4. Download my locking scripts. Put them in an empty folder where you plan to store the game.
5. Double click the `reset.py`. The RMXP files should now be in the folder.

Usage
=======
* Use `lock.py` to lock the game. **Only work on the game when it is locked.** It will automatically get the updates anyone else has made. Make sure you're using the file with `.py` as a `lock` with no extension may exist if the game is currently locked.
* Use `unlock.py` to unlock the game. It will automatically save your changes to the repository.
* Use `reset.py` to prepare a new folder for use or clear all local changes in an existing version of the project (i.e. reset to what is on the online repository).

Important note
================
If the command window that pops up automatically closes without you clicking enter or the close button, that means an error occurred. Manually open a command window, navigate to the Python script location, and run `python <script name>`. The error will be displayed. Send me the error so I can fix the problem.