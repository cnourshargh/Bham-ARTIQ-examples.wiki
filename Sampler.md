For official Sampler page, [click here](https://github.com/sinara-hw/Sampler/wiki)
## Overview
The Sampler is an 8 channel, 16 bit ADC. The sampler hardware is capable of 1.5 MS/s update rate on all 8 channels simultaneously, however ARTIQ adds timing overheads which means it is not possible to achieve this sampling rate. It has a selectable, per channel gain (1, 10, 100, or 1000). The highest sampling frequency I have been able to achieve is about 10kHz, using the Sampler_MultipleSamples.py code below.
## Specifications
The sampler has an analogue bandwidth(-6dB) of 200kHz with G = 1,10,100 and a bandwidth of 90kHz with G = 1000. The input voltage range is -10V to 10V with G = 1, -1V to +1V with G = 10, -100mV to +100mV with G = 100, and -10mV to 10mV with G = 1000. 
## Code Examples
#### [Sampler_SingleSample.py](https://github.com/cnourshargh/Bham-ARTIQ-examples/blob/master/Sampler_SingleSample.py)
#### [Sampler_MultipleSamples.py](https://github.com/cnourshargh/Bham-ARTIQ-examples/blob/master/Sampler_MultipleSamples.py)

## Schematics
[Click here for Sampler Schematic](https://github.com/sinara-hw/Sampler/releases/download/Sampler%2Fv2.2/Sampler.PDF)