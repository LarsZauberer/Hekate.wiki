# Exporting / Packaging
### Step 1
Make sure every pip dependency is in a `requirements.txt` file

### Step 2
Make sure you have a setup.py file from the engine. In this file you can also
configure what files should get into the engine too. You can also select your
platforms you want to export it too. (tested: Windows, Ubuntu)

### Step 3
Run the command
```
python autopackage.py
```
This will package and compile everything into a new build directory.

You can also run it with the argument `--debug`. This makes your packaging a bit
faster. But makes the build folder a bit bigger, so just use it for quicker
debugging if you export your game frequently.

### Step 4
That's it! You can find the executable in the folder of your platform. Now you
can ship it your do whatever you want.

! Important! Currently the process doesn't work with python version 3.8+. This
is due some problems with panda3d. We hope this will be fixed soon.