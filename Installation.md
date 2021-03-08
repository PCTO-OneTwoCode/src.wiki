<img title="" src="https://cdn.discordapp.com/attachments/816631707817869323/816632585970122752/LogoPNG.png" alt="" data-align="center" width="286">

## Installation:

### Dependency
#### Using setup (Linux):
* clone repository: `git clone https://github.com/PCTO-OneTwoCode/src.git`
* enter cloned directory: `cd src/`
* give permissions to the setup: `chmod +x setup.sh`
* run setup with sudo permissions: `sudo setup.sh`

[![asciicast](https://asciinema.org/a/397436.svg)](https://asciinema.org/a/397436)

#### Manual install (Debian-based):
* update packages: `sudo apt update`
* install python 3: `sudo apt install python3`
* install pip: `sudo apt install python3-pip`
* install python dependencys: `sudo pip install -r requirements.txt`

#### Manual install (Arch-based):
* update packages: `sudo pacmam -Syyuu`
* install python 3: `sudo pacman -S python3`
* install pip: `sudo pacman -S python-pip`
* install python dependencys: `sudo pip install -r requirements.txt`

## Run game:

* cd into the folder `cd src/`
* run main.py `python main.py`
* you can change the screen size by changing the values ​​in the main.py file at this line `screen = pygame.display.set_mode((1000,600))`

