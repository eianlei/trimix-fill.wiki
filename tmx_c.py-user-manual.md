# tmx_c.py Command line version 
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