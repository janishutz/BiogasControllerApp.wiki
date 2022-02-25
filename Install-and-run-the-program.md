# Let's download the App!

## Windows (all versions)
1. Go to the main page, click on the release you'd like to download (located on the right)
2. Download the executable, run it and follow the steps in the setup

## GNU/Linux (all distros), MacOS (for now)
1. Download the source code of the latest release
2. Extract the folder "BiogasControllerApp VX.x".
3. Open a terminal and type `pip install kivy[base]`, press enter.
4. Once the other installation is done, type: `pip install pyserial`


# Run the app

## Windows (all versions)
1. Double click the desktop shortcut, use windows search, open it using the start menu entry or by navigating into the save folder

## GNU/Linux (all distros)
1. Open a terminal and cd into the folder where you saved the folder beforehands
2. type `python3 biogascontrollerapp.py`

## MacOS (all versions)
1. Open the terminal. 
2. If you know where exactly you have saved the folder you downloaded before, then you can head to step 4.
3. Locate your downloaded file in Finder and remember the file path to it.
4. head to the terminal and type `cd ./[followed by the path. Put a slash (/) after every folder name. You may use the tab key to autocomplete]`. Important! Do not write the quotation marks nor the square brackets with its content! Also, do not type in the last slash and also not the name of the python file you are going to execute.
5. Now type in `python3 biogascontrollerapp.py`. Same here, without the quotation marks

# DOWNLOAD dev versions (if you run into a bug, then this may help)
The process is similar on every operating system, though the installation process for git is different as well as the one for python. You may also download the file as zip from the main page and skip the installation process for git and the git cloning steps.
## Installing GIT
### GNU/Linux
1. open a bash terminal

#### Debian / Ubuntu based distros
2. type `sudo apt-get install git`

#### Arch based distros
2. type `sudo pacman install git`

#### Fedora based distros
2. type `sudo dnf -y install git`


### MacOS
1. open a terminal and type: `sudo port install git`

### Windows
1. head to this link, download and install the package: https://git-scm.com/download/win

## Installing Python + required packages:
### GNU/Linux (most distros)
1. Python is preinstalled, though you‘ll need to install pip on most distros. Use `sudo (your package manager name here, (apt-get for ubuntu / debian based distros; dnf for fedora and pacman for arch based)) install pip`
2. copy & paste the following commands into your terminal:
`pip install pyserial`
`pip install kivy[base]`

### MacOS
1. head to this link, install python and make sure you have pip selected: https://www.python.org/downloads/macos/ (be sure to download python 3.8, as newer versions may come in conflict with kivy.
2. now open a terminal and type the following commands:
`pip install pyserial`
`pip install kivy[base]`

### Windows
1. head to this link, install python and make sure you have pip selected: https://www.python.org/downloads/windows/ (be sure to download python 3.8 as newer versions may come in conflict with kivy.
2. now open the command prompt (by typing „cmd“ into the search bar for example
3. type the following commands:
`pip install pyserial`
`pip install kivy[base]`


## Cloning the repository
Now that you have all of the dependencies installed on your system you may now clone the git repository. This works pretty much the same on every operating system.
1. Go ahead and open the terminal (GNU/Linux and MacOS) or the Command Prompt (Windows) and type the following 
`git clone https://github.com/simplePCBuilding/BiogasControllerApp.git`
2. This will clone the repository into your home folder (GNU/Linux), Users folder (MacOS and Windows)

## Launching the app
1. On MacOS and Linux use the following command to head into the folder you just cloned the repository into:
`cd ./BiogasControllerApp`, press tab, then type `BiogasControllerApp` and press tab again. Finally, press enter.
On Windows open your Explorer, navigate into the users folder (it is located on your C drive), then into the BiogasControllerApp-main-Folder, then into BiogasControllerApp-V2.x (whereas x is to be replaced with whatever folder‘s in there with that structure). Then click on the bar where you can find the path. Type in „cmd“.
2. You may start the app by typing `python3 biogascontrollerapp.py`
