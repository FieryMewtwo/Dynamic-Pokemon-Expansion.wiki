1. Download devkitARM. Follow the instructions in the installer.
For Windows users, follow steps 4-6 from this tutorial as well:
https://www.pokecommunity.com/showpost.php?p=8825585&postcount=96

NOTE: It's important that the only devkitPro package on your system is devkitARM (as in delete the others if you 
have them.) Download python (version 3.7.2).
After downloading and before proceeding to install make sure that the 'Add to path' 
checkbox is ticked, otherwise you'll have to add the python path in the environment 
variables manually.

**NOTE**: If a python version lower than 3.6 is installed, you'll need to uninstall it and manually
remove it from your path before installing the newer version of Python.

3. Download the ```master``` folder from this GitHub page.
(click 'Clone or Download', then 'Download ZIP')

4. Get your FireRed ROM, rename it BPRE0.gba and 
place it the main (master) folder.

5. To decide the offsets where you want to insert the code:

a) In the 'make.py' file in the folder 'scripts' change OFFSET_TO_PUT=YYY to the location 
   you want to insert the data (let it be X). Don't worry about changing 'insert.py' also.
   'make.py' automatically updates the 'insert.py' file and linker file.
 
7. Run cmd.exe in the main folder. You can do this by typing 'cmd' and hitting enter in the 
url address or selecting 'run command prompt from here' from right clicking on empty space 
while holding the shift key.

8. Only if you would like to use the data extractor, in the command prompt window,
type 'python scripts//data_extractor.py' This extracts the graphics data from 
BPRE0.gba and places it in the directory *extracted*. Make sure to update the
files in **src** with this extracted data. Do not overwrite the files in **src**.
Only replace Pokémon that are in your hack. Leave the expanded graphics data alone.

9. Once you're done editing the source files to your liking, in the command prompt window, 
type 'python scripts//make.py'. If you have never compiled before, the first time
compilation will take a few minutes. However, as long as you don't clean the build
data, all following compilations will be much quicker.
  
A new gba file will appear named test.gba (and an offsets.ini file.)
That is your hacked ROM file. You can use that file in an emulator like mGBA to play the game, or write it to a Game Boy Advance flash cart and play it on original hardware.
