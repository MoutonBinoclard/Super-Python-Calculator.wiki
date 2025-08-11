<p align="center">
  <img src="assets/spc_pc_v7.png" alt="SPC Logo" width="200"/>
</p>

## Method 1 : Download the lastest realease

### Download the latest release
https://github.com/MoutonBinoclard/Super-Python-Calculator/releases/latest

### Unzip the files
Unzip the folder by using a tool like WinRAR, 7-Zip, or the built-in Windows extractor.

### Edit the settings
To edit the settings, run `settings_editor.exe`. This will allow you to change the scoring system, the name, the logo, and other configurations. After making your changes, make sure to save them.

### Run the calculator
To run the calculator, double-click on SPC.exe, the results will be saved in the results folder.


## Method 2 : Installing Python

### Install Python and an IDE
Here I'll use VS Code with python

To run this script, you'll need to have Python 3.x installed on your machine and an IDE (like Visual Studio Code, PyCharm, etc.).

1. Download and install [Python](https://www.python.org/downloads/). To make it work, make sure to check the box "Add Python to PATH" during installation.
2. Download and install [Visual Studio Code](https://code.visualstudio.com/).
3. Open Visual Studio Code and install the Python extension (if not already installed).

### Load SPC in the IDE

1. Open the folder where you unzipped the SPC files in Visual Studio Code.
2. Open the SPC.py file in Visual Studio Code.
3. Make sure to trust the window

### Install missing libraries and run the script

1. There will be some libraries missing, so open the terminal in Visual Studio Code (View > Terminal) and run the following command to install the required libraries:
   ```bash
   pip install matplotlib pandas
   ```
2. If there are still some missing libraries, try to read the error and install what is missing.
3. Once all the libraries are installed, you can run the script by clicking on the green play button in the top right corner of Visual Studio Code or by typing `python SPC.py` in the terminal.