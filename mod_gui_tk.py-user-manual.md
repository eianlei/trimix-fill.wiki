# Usage of mod_gui_tk.py
This is a simple GUI application to calculate MOD = Maximum Operating Depth for a breathing gas mix.
It is dependent on tkinter for graphics.
You can start it by invoking command

``python mod_gui_tk.py ``

You should see the following window popping up:

![](https://github.com/eianlei/trimix-fill/blob/master/mod_gui_tk.JPG)

Maximum operating depth is calculated in meters for the mix at ppO2 you specify. 
* Enter O2% in percentage
* Enter ppO2 in bar (ATA). 

## error checking
There is none.

# dependencies
* The GUI uses [tkinter](https://wiki.python.org/moin/TkInter) widgets. 
* calculation depends on tmx_calc.py

tkinter is included by default in [Python 3 installation](https://www.python.org/downloads/) so this should work out of the box.

# other variants
There are also variants based on [PyQt5](https://pypi.python.org/pypi/PyQt5).

# What is MOD?
See [wikipedia for MOD details](https://en.wikipedia.org/wiki/Maximum_operating_depth)

# Disclaimer
Use this application at your own risk, the author provides no guarantees about the correctness of the application, and assumes no liability for the use of it for any purpose!

* In no event should you consider blending breathing gases without proper training!
* In no event should you consider scuba diving with mixed gases without proper training!
* Ignoring these warnings can cause your **death** or **serious and permanent injuries**!
