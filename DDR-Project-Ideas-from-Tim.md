Writing training and course materials for LiteDRAM (and just general documentation) would be an excellent grant proposal! Just improving the testing would be great too!

Feel free to reach out to Florent Kermarrec <[florent@enjoy-digital.fr](mailto:florent@enjoy-digital.fr)> and see if he has any suggestions for you too.

Some ideas I had around LiteDRAM and memory in general;
* Porting to new parts (Intel, Lattice Nexus line, Microsemi PolarFire, others?)
* Adding support for HBM / HBM2 / etc
* Building out a performance and benchmarking test suite.
* Improving the testing and simulation.
* Analysis of resource usage and identifying optimization opportunities.
* Creating fully open source simulation models of the DRAM modules.
* Doing emag simulation of DDR traces on PCB using only open source tools.
* Memory encryption support.
* As many different types of ECC modes as possible -- single module ECC, cross module ECC, reed solomon, chip kill, raid5 / raid6 style (IE loose complete modules), non-uniform ECC (some regions having strong error correction, some regions having low error correction).
* Porting OMI from IBM (https://abopen.com/news/openpower-foundation-ibm-release-fire-and-ice-omi-reference-implementations/)
* New caching strategies.
* High performance memory to memory copying functionality.
* High performance memory zeroing functionality
* Stuff around using this controller in an ASIC
* Testing the memory controller in weird environments -- cryo-cooled maybe?
* Looking forward to proposals around this area!