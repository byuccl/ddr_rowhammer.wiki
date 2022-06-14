# Litex DDR Controller

This page provides information and documentation about the [Litex DDR controller](https://github.com/enjoy-digital/litedram/tree/master/litedram).

## Definitions
  * **SDR**: Single Data Rate SDRAM
  * **DDR**: Double-Data Rate SDRAM
  * **QDR**: Quad-Data Rate
  * **DFI**: [DDR PHY Interface](https://www.ddr-phy.org/)
  * **RPC**: Reduced Pin Count DDR
  * **SPD**: [Serial Presence Detect](https://en.wikipedia.org/wiki/Serial_presence_detect)
  * **SIMM**: Single in-line memory modules
  * **DIMM**: [Dual In-line Memory Module](https://en.wikipedia.org/wiki/DIMM)
  * **SO-DIMM**: Small size DIMM (used in laptops)
  * **CSR**: Control-Status Register

## Repository Organization

* [Top](https://github.com/enjoy-digital/litedram):
  * [bench](https://github.com/enjoy-digital/litedram/tree/master/bench): board specific test benches (seems to correspond to examples)
  * [doc](https://github.com/enjoy-digital/litedram/tree/master/doc): diagrams and [figures](https://github.com/enjoy-digital/litedram/blob/master/doc/architecture.png)
  * [examples](https://github.com/enjoy-digital/litedram/tree/master/examples): .yaml files providing example board implementations of the core
  * [litedram](https://github.com/enjoy-digital/litedram/tree/master/litedram): litedram sources
  * [test](https://github.com/enjoy-digital/litedram/tree/master/test): module testbench files

[litedram](https://github.com/enjoy-digital/litedram/tree/master/litedram): top-level directory of litedram sources
  * [common.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/common.py): Constants and functions used throughout the core
  * [dfii.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/dfii.py): Provides functions to support [DDR PHY Interface (DFI)](https://www.ddr-phy.org/)
  * [gen.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/gen.py): Used to generate a verilog DDR core _outside_ of the litex SoC environment (the core is intended to be used in the litex SoC environment). Uses the yaml files in the [examples](https://github.com/enjoy-digital/litedram/tree/master/examples) directory to build a verlog core. Limited to those boards with a corresponding yaml file.
  * [init.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/init.py): Functions and constants to support the initialization phase of the DDR (including initialization sequences). 
  * [modules.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/modules.py): Functions and constants to support DRAM modules (rather than individual devices). Also contains lots of constants of different DDR devices.

[litedram/core](https://github.com/enjoy-digital/litedram/tree/master/litedram/core)
  * [bandwidth.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/core/bandwidth.py): Used to measure the bandwidth of the DDR controller.
  * [bankmachine.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/core/bankmachine.py): Converts address requests to DRAM commands in banks and active rows. 
  * [controller.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/core/controller.py): The actual controller module. Instances a front end interface, refresh module, bankmachine, and multiplexer.
  * [crossbar.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/core/crossbar.py): Implements a cross bar that maps requests from masters to the banks. Implements address translation.
  * [multiplexer.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/core/multiplexer.py): Implements arbitration.
  * [refresher.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/core/refresher.py): Executes the refresh commands.

[litedram/frontend](https://github.com/enjoy-digital/litedram/tree/master/litedram/frontend)
  * [adapter.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/frontend/adapter.py): Provides up and down conversion of data width to adapt the controller to the external interface.
  * [axi.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/frontend/axi.py): Converts native ports to AXI ports.
  * [bist.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/frontend/bist.py): A built in self test module for liteDRAM. Memory pattern generators and checkers.
  * [dma.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/frontend/dma.py): Provides DMA read and write to the DRAM. Includes fifos.
  * [ecc.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/frontend/ecc.py): Adds ECC to native ports.
  * [fifo.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/frontend/fifo.py): Provide FIFO interface to DDR. Treat DRAM interface as FIFO rather than random accdess.
  * [wishbone.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/frontend/wishbone.py): Provides Wishbone interface to DDR.

[litedram/phy](https://github.com/enjoy-digital/litedram/tree/master/litedram/phy)
  * [dfi.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/dfi.py)
  * [ecp5ddrphy.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/ecp5ddrphy.py)
  * [gensdrphy.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/gensdrphy.py)
  * [model.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/model.py)
  * [s6ddrphy.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/s6ddrphy.py)
  * [s7common.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/s7common.py)
  * [s7ddrphy.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/s7ddrphy.py)
  * [sim_utils.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/sim_utils.py)
  * [usddrphy.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/usddrphy.py)
  * [utils.py](https://github.com/enjoy-digital/litedram/blob/master/litedram/phy/utils.py)

