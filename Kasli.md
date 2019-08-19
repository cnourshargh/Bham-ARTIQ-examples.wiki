For official Kasli page, [click here](https://github.com/sinara-hw/Kasli/wiki)
## Overview
Kasli is an FPGA (field programmable gate array) carrier. This is the board from which the rest of the Sinara device is controlled. It acts either as an ARTIQ master, or as a slave. As a master, the code is run on the FPGA and the Kasli board controlls all the other boards in its device and any connected devices. As a slave, it is controlled by a separate master via a DRTIO connector. We have not attempted using more than one Sinara device so have no experience using a Kasli in slave mode. 

## Specifications


## Code Examples
#### [LED_OnOffPulse.py](https://github.com/cnourshargh/Bham-ARTIQ-examples/blob/master/LED_OnOffPulse.py)
#### [LED_Parallel.py](https://github.com/cnourshargh/Bham-ARTIQ-examples/blob/master/LED_Parallel.py)