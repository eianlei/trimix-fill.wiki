# Introduction
"trimix-fill-3.py" is a Python-3 script using tkinter (v 8.5 or higher) as the GUI framework.

It is intended for certified Trimix gas blenders, who blend gases for technical scuba diving.
It calculates trimix gas blending for 3 different fill methods:
1. PARTIAL PRESSURE BLENDING, where pure Helium and pure Oxygen are decanted from storage tanks to scuba tank separately and the scuba tank is then topped with air from a compressor. 
1. Nitrox Continuous Flow Mixing (CFM), where pure Helium is decanted from storage tank, and the scuba tank is then topped with Nitrox from a CFM capable compressor system (Oxygen mixed to compressor input).
1. Trimix Continuous Flow Mixing (CFM), where Helium and Oxygen are mixed to the compressor input.

It works also for Nitrox fills, if setting Helium values to zero.
# Disclaimer
Use this application at your own risk, the author provides no guarantees about the correctness of the application, and assumes no liability for the use of it for any purpose!

# Usage
Run the "trimix-fill-3.py" module and a GUI window will open.

![mainwin](https://github.com/eianlei/trimix-fill/blob/master/doc/trimix-fill-main-window.JPG)

Then fill the input values. Default values are provided and unless they need changing, there is no need to edit them.



# Supported platforms
The script has been tested on
* Windows 7 system with Python 3.6.1 and Tk version 8.6.6
* Linux 
It probably also works on MAC, but I have not tested this.

