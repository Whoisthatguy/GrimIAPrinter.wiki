### Installation and Overview

This console app prints items that are saved into the sqlite database of the GD Item Assistant.  
This means the app will **NOT** print items that are in your normal Grim Dawn stash.

**Installation:**

Get the latest release from [here](https://github.com/Whoisthatguy/GrimIAPrinter/releases) and install it on your computer.

***
**Usage:**

Either use the comandline interface or set your desired settings as start parameters or write your settings into GrimIAPrinter.exe.config (recommended because its faster and your settings will probably stay the same). The commandline interface will only show up if you start the app with 0 startparameters and if it is enabled in the config (enabled by default).  
The app will require admin rights to run, because it will try to modify it's own config and write a logfile in its folder.  
This is not possible under normal user rights if the app was installed into C:\Program Files (x86) for example. 
***
**After Installation:**

I highly recommend to either put your settings into the config (prefered) or write a batch file with startup parameters. 
A description of all settings/starupparameters can be found [here](https://github.com/Whoisthatguy/GrimIAPrinter/wiki/ParametersConfigSettings).  
The GrimIAPrinter.exe.config will be in the installation directory.  
Default path should be: C:\Program Files (x86)\GrimIAPrinter  
Both options will save you lots of time by not typing your desired configuration everytime.  
The commandline interface is nice for testing stuff or for trying a specific new configuration.  

Setting up GrimIAPrinter.exe.config:

To do that **fill out at least the GD ItemAssistant Database Path** in the config.  
Also in GrimIAPrinter.exe.config -> CmdLineInputsEnabled write "false" instead of "true".  
Lasty edit the desired filter options in GrimIAPrinter.exe.config -> appsettings  
Then you re done save the config and you can just doubleclick the GrimIAPrinter.exe. 

The second best option would be to setup your startparameters once.
How to do that in 4 simple steps:
1. Create a new txt file and use any way to edit it.
2. write: start "" PATHTOGRIMIAPRINTEREXE PARAMS
   Example: start "" "C:\Program Files (x86)\GrimIAPrinter\GrimIAPrinter.exe" -db:"C:\Users\YOURWINUSER\AppData\Local\EvilSoft\IAGD\data\userdata.db" -ilvl:"84" -r:"green" -ex:"Spectral Longsword, Troll Bonecrusher" -out:"C:\Users\YOURWINUSER\Desktop\GrimIAPrinterOutput" -f:"googlesheets"
3. save the file as Batch file or change the file extension to .bat after saving. 
4. Doublclick the Batch file.

Enjoy.