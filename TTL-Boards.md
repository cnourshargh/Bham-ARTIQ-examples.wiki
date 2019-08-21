For official TTL board pages, [click here (BNC)](https://github.com/sinara-hw/DIO_BNC/wiki) and [click here (SMA)](https://github.com/sinara-hw/DIO_SMA/wiki)
## Overview
The TTL boards each provide 8 channels of digital input/output channels. The channels can be selected as either input or output however some of the channels may be fixed as either input or output.
## Specifications
The TTL channels have selectable 50Ohm termination, and there are LEDs on the front panel to indicate the termination mode of each channel. The maximum toggle rate is 150MHz which corresponds to a minimum pulse width of approximately 3ns. I have not been able to check a pulse this short as I have not had a fast enough oscilloscope.

## Code Examples
#### [TTLout_OnOffPulse.py](https://github.com/cnourshargh/Bham-ARTIQ-examples/blob/master/TTLout_OnOffPulse.py)
Code demonstrating basic use of a TTL output channel 
- Switch TTL output on
- Switch TTL output off
- Pulse TTL output

#### [TTLin_SingleRead.py](https://github.com/cnourshargh/Bham-ARTIQ-examples/blob/master/TTLin_SingleRead.py)
Code demonstrating basic reading of a TTL input channel
- Reads TTL input (1 or 0)
- Prints TTL input

#### [TTLin_Trigger.py](https://github.com/cnourshargh/Bham-ARTIQ-examples/blob/master/TTLin_Trigger.py)
Code demonstrating basic use of TTL input channel as Trigger
- Scans TTL input for rising edges for fixed interval
- Gives TTL output if rising edge is detected in time interval
  - Timing is deterministic between input and output

## Schematics
[Click here for schematic of BNC TTL EEM](https://github.com/sinara-hw/DIO_BNC/releases/download/DIO_BNC%2Fv1.3/DIO_BNC.PDF)  
[Click here for schematic of SMA TTL EEM](https://github.com/sinara-hw/DIO_SMA/releases/download/v1.1/DIO-SMA.PDF)