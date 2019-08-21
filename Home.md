This Wiki, along with the associated repository, was produced in August 2019 by Camron Nourshargh and Rustin Nourshargh while working in the Atom Interferometry Group at Birmingham University. It was produced as a summer project, the main goals of which were to gain a better understanding of how to use ARTIQ, and to produce example code and documentation to introduce beginners to the Sinara Device. Most of the Hardware details have been extracted from the [Official Sinara Hardware Wiki](https://github.com/sinara-hw/meta/wiki). We had hoped to merge this documentation with the [Official ARTIQ Docs](https://m-labs.hk/artiq/manual-beta/), however this was not possible due to the timescale over which this project occurred. The code in this repository has not been Flake8 formatted. It has only been tested on a single Sinara device, the device db for which can be found in the repository. 

## Boards
### [Kasli](https://github.com/cnourshargh/Bham-ARTIQ-examples/wiki/Kasli)
An FPGA carrier that controls all other boards in the Sinara device.

### [TTL Boards](https://github.com/cnourshargh/Bham-ARTIQ-examples/wiki/TTL-Boards)
A board with 8 digital input/output channels, either with BNC or SMA connectors.

### [Zotino](https://github.com/cnourshargh/Bham-ARTIQ-examples/wiki/Zotino)
A 32 channel DAC with a HD68 connector output. 


### [Urukul](https://github.com/cnourshargh/Bham-ARTIQ-examples/wiki/Urukul)
A 4 channel DDS with SMA connectors. It has an additional SMA connector for an optional external clock.

### [Sampler](https://github.com/cnourshargh/Bham-ARTIQ-examples/wiki/Sampler)
An 8 channel ADC with BNC connectors.

## Content to be Looked into
- SU-servo
  - With the right configuration of firmware and bitstreams, along with two EEM cables connecting the sampler and urukul, you can use the Sinara device as an intensity servo. We unfortunately do not have the correct configuration of firmware and bitstreams.
  - For more information regarding the SU-servo, [see this forum](https://forum.m-labs.hk/d/19-suservo-sample-code/5)