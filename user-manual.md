# "trimix-fill" project introduction
"trimix-fill" project is for developing a Python-3 application for doing Trimix fill calculations.
There are two versions:
* GUI version tmx_gui.py
* command line version tmx_c.py

Both of these are using the same python module tmx_calc.py, which does the actual calculation and also produces text strings for human readable output.
"tmx_gui.py" is implemented in Python-3 using tkinter (v 8.5 or higher) as the GUI framework and works on any desktop platform where you can run tkinter. 
"tmx_c.py" uses argparse for parsing input arguments and works on many desktop platforms.

The application is intended for certified [Trimix](https://en.wikipedia.org/wiki/Trimix_(breathing_gas)) gas blenders, who [blend gases](https://en.wikipedia.org/wiki/Gas_blending_for_scuba_diving) for [technical scuba diving](https://en.wikipedia.org/wiki/Technical_diving).
It calculates trimix gas blending for 3 +2 different fill methods, 3 technical gas fill methods, and 2 rec-type fills:
1. [PARTIAL PRESSURE BLENDING](https://en.wikipedia.org/wiki/Gas_blending#Partial_pressure_blending), where pure Helium and pure Oxygen are decanted from storage tanks to scuba tank separately and the scuba tank is then topped with air from a compressor. 
1. Nitrox [Continuous Flow Mixing (CFM)](https://en.wikipedia.org/wiki/Gas_blending#Additive), where pure Helium is decanted from storage tank, and the scuba tank is then topped with Nitrox from a CFM capable compressor system (Oxygen mixed to compressor input).
1. Trimix Continuous Flow Mixing (CFM), where Helium and Oxygen are mixed to the compressor input.

1. Plain air filling. Included here for the cases when you want to see what mix you get when there are remains of a technical gas mix and only air fill is available.
1. Plain Nitrox CFM filling

It works also for [Nitrox](https://en.wikipedia.org/wiki/Nitrox) fills, if setting Helium values to zero, or selecting the plain Nitrox fill method.

The idea is that you enter to the application the pressure and gas mix that you have in your scuba tank currently, and then set your wanted target mix. The application calculates how the fill must be done to achieve your target. If the desired mix cannot be made, then the application will tell that too. You can also set Helium and/or Oxygen targets off and see what mix you get if topping with plain air or Nitrox.

# Disclaimer
Use this application at your own risk, the author provides no guarantees about the correctness of the application, and assumes no liability for the use of it for any purpose!

* In no event should you consider blending breathing gases without proper training!
* In no event should you consider scuba diving with mixed gases without proper training!
* Ignoring these warnings can cause your **death** or **serious and permanent injuries**!


# Usage of the GUI version
Run the "tmx_gui.py" module and a GUI window will open.

_Note that the screenshot shown may not be from the latest version!_
![mainwin](https://github.com/eianlei/trimix-fill/blob/master/tmx_gui-snap.JPG)

* Then fill the input values. 
    * see details below
    * Default values are provided and unless they need changing, there is no need to edit them.
* Select with the radio buttons, which of the fill methods you want to use.
* optionally click checkbox "no He target" ~~or "no O2 target"~~, see details below
* press "Calculate" to get the Result to the scrollable text widget at bottom of the window
* pressing Enter is same as pressing "Calculate"
* "HELP" button launches this wiki page in web browser
* The output result is automatically copied to system clipboard as text, and can be pasted to other applications
* if there is an error, then an error dialog will pop up, and you need to click OK to continue

## The input fields are:
| entry label | Description | default |
| --- | --- | --- |
| current tank pressure (bar) | Tank pressure in bars | 0 = empty |
| current tank Oxygen (%) | Oxygen percentage in the tank now | 21% = air |
| current tank Helium (%) | Oxygen percentage in the tank now | 35% (for TMX21/25) |
| wanted end pressure (bar) | Planned tank pressure after the fill is completed | 200 bar |
| wanted Oxygen (%) | Planned Oxygen percentage after the fill  | 21% = air |
| wanted Helium (%) | Planned Helium percentage after the fill  | 35% (for TMX21/25)  |
| ppO2 for MOD (ATA) | Oxygen Partial Pressure limit for MOD | 1.4 bar, usual for bottom gas |
| tank size (liters) | used for calculating fill cost | 24 (twin 12 liter) |
| cost of Oxygen (€/m^3) | per cubic meter = 1000 liters in Euros  | 4.15 |
| cost of Helium (€/m^3) | per cubic meter = 1000 liters in Euros  | 25 |
| cost of compressor fill (€) | one time charge per compressor run | 5 |

## checkbox "no He target"
Optionally click checkbox "no He target", if you are not filling more Helium and do not care what Helium content will be after the fill. This is useful when having some left over Helium in tank but not bleeding it out, and you want to find out what mix you would get. 

You can also select fill method air or Nitrox to achieve the same result and selecting those will automatically set this checkbox on.

## no O2 target
Select fill method air to see what kind of mix you get if topping with plain air.

This is useful when the previous mix has O2% <> 21%, and you are filling air and would not know what the resulting O2% would be. The app will then just calculate what kind of mix you will get. 

## input value limits
Input values are sanity checked for reasonable limits
* Percentages must be between 0 to 100
* Oxygen (%) + Helium (%) must be < 100%
* Tank pressure must be >= 0 and <= 300 bar

## CFM fill limits
* CFM input Oxygen (%) must not exceed 36%, because compressor may explode
* CFM input Helium (%) must not exceed 35%, because compressor may over heat
* CFM input Oxygen (%) can not be below 21%, because air

## MOD 
Maximum operating depth is calculated in meters for the mix at ppO2 you specify.
Enter ppO2 in bar (ATA).
See [wikipedia] (https://en.wikipedia.org/wiki/Maximum_operating_depth)


## output window
All output goes to a scrollable text window, which is actually editable. 
You can try lot of different mixes and all the results will be available in the text widget.
You can even edit the text to make your own notes, and the copy the text via system clipboard to other applications. 

# Command line version
* Run the "tmx_c.py" with proper arguments on Linux terminal or Windows Command window
* python tmx_c.py -h prints out the usage

``` 
usage: tmx_c.py [-h] [-m {pp,cfm,tmx}] [-sb START_BAR] [-eb END_BAR]
                [-so START_O2] [-sh START_HE] [-eo END_O2] [-eh END_HE] [-i]
                [-c] [-l LITERS] [-co O2_EUR] [-ch HE_EUR] [-cf FILL_EUR] [-v]
calculates trimix blending for 3 different fill methods and optionally the
cost of filling
optional arguments:
  -h, --help       show this help message and exit
  -m {pp,cfm,tmx}  fill method (default: tmx)
  -sb START_BAR    start bar (default: 0)
  -eb END_BAR      end bar (default: 200)
  -so START_O2     start O2 pct (default: 21)
  -sh START_HE     start He pct (default: 35)
  -eo END_O2       end O2 pct (default: 21)
  -eh END_HE       end He pct (default: 35)
  -i               ignore helium target and no He filled
  -c               calculate also cost, use args l, co, ch, cf
  -l LITERS        tank volume in liters (default: 24)
  -co O2_EUR       oxygen cost eur/cu-m (default: 4)
  -ch HE_EUR       helium cost eur/cu-m (default: 25)
  -cf FILL_EUR     fill cost air in eur (default: 5)
  -v               verbose output with all input/output data
use at your own risk!
``` 

**Note:** -m options {air, nx} not implemented yet on command line, only at GUI!

# Unit system
* Metric and EU units, Imperial units not supported
* decimal separator is dot "." not comma ","
* Currently only bar can be used as pressure unit, PSI not supported
* Gas mixes as percentages
* Tank size in liters (cu-ft not supported)

# Gas laws used for calculation
The calculation formulas are based on the [ideal gas law](https://en.wikipedia.org/wiki/Ideal_gas_law).
There are more accurate models such as the [Van der Waals equation](https://en.wikipedia.org/wiki/Van_der_Waals_equation).

Adiabatic heating and cooling due to compression and decompression of gases is not taken into account. 

# Supported platforms
The script has been tested on
* Windows 7 with Python 3.6.1 and Tk version 8.6.6
** probably also Win 8 and 10, but have not tested this
* Linux, Red Hat 6.8,  with Python 3.6.1 and Tk version 8.5.7
* It probably also works on MAC, but I have not tested this.
* Will not run on Android as such. But an Android app might be there in the future...

## Install Python
Latest Python version can be downloaded for free from [www.python.org](https://www.python.org/downloads/)

Python is available for Windows, Linux/UNIX, Mac OS X.

## Python 2 not supported
Script is written for Python 3 and will not work as such in older Python versions.

## Tk 8.5
[Tkinter](https://wiki.python.org/moin/TkInter) is Python's de-facto standard GUI (Graphical User Interface) package.
This script uses the "new" Tk themed widget set introduced at 8.5 release. Will not work with older versions of Tk.

Note that tkinter package is included with usual Python distributions, so it should work out of the box.

