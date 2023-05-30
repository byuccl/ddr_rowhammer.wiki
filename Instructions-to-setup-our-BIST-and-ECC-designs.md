

## Quick setup

### Setting up our BIST project

1. Clone this repository 
```git clone https://github.com/byuccl/ddr_rowhammer```

2. Run the following commands:
```
cd ./ddr_rowhammer
git checkout beam-test-changed-bist
cd beam-test/soc
```

Note: If the default location of Vivado is not ```/tools/Xilinx/Vivado```, find the directory Vivado is installed, and run the command ```export VIVADO_LOCATION={}/Vivado```, where {} is the location of Vivado.

Here are the makefile commands to use after the Vivado path has been set:
* ```make deps```: This will install litex and all its submoduled repositories in a virtual environment with our forked litex and litedram repositories containing our BIST designs. To use the litex version setup in this virtual environment, run ```source env.sh```.
* ```make build```: This will setup litex and all the submodules as described above and use Litex to generate a bitstream located in build>antmicro_datacenter_ddr4_test_board>gateware. 
* ```make load```: Only to be used after the bitstream has been generated, this will load the bitstream to the board. (Make sure the board is plugged in.)

Note: If switching branches, run ```make clean``` beforehand to deinit the submodules.

3. After the bitstream has loaded, source the virtual environment (run ```source env.sh```) and run the command ```litex_term /dev/ttyUSB```. (press tab to autocomplete, should be the second ttyUSB device that comes up ex. ttyUSB2.) Press enter if no ```litex>``` prompt appears for one to come up.

4. The five commands added are ```sdram_bist_pat <32-bit value>```, ```sdram_bist_writer <length> <beginning_address>```, ```sdram_bist_reader <length> <beginning_address>```, ```sdram_bist_info```, and ```sdram_bist```. For information on any of these, type in the command with no arguments and press enter.
* Run ```sdram_bist_pat``` with a pattern for the argument (for example, ```sdram_bist_pat 0xa5a5a5a5```). This value will be duplicated and concatenated to fit the dram data width.
* Run ```sdram_bist_info``` to get the number of bits in the address width and data width.
* Run ```sdram_bist_writer``` to write the pattern set in ```sdram_bist_pat``` to the DRAM. The first argument is the starting address, and the second is the number of addresses past the starting address. (For example, ```sdram_bist_writer 0x0 0xffff``` will write the pattern set in sdram_bist_pat to addresses 0x0 - 0xffff).
* Run ```sdram_bist_reader``` to run a checker that reads the data back and checks that it matches the data set in ```sdram_bist_pat```. The first argument is the starting address, and the second is the number of addresses to read past the starting address. (For example, ```sdram_bist_reader 0x0 0xffff``` will check the data in addresses 0x0 and 0xffff.)
* Run ```sdram_bist``` to run a continuous bist function. The first argument is the number of DRAM data words to write. The second is the number of clock cycles to have the BIST delay. The third is the address mode: 0 for set address mode, 1 for increment address mode. The fourth is the writer mode: 0 for write once read always and 1 for write / read always. (For example, ```sdram_bist 0xffff 10000000 1 1```)


### Setting up our ECC project

1. Clone this repository 
```git clone https://github.com/byuccl/ddr_rowhammer```

2. Run the following commands:
```
cd ./ddr_rowhammer
git checkout ecc_build
cd beam-test/soc
```

Note: If the default location of Vivado is not ```/tools/Xilinx/Vivado```, find the directory Vivado is installed, and run the command ```export VIVADO_LOCATION={}/Vivado```, where {} is the location of Vivado.


Here are the makefile commands to use after the Vivado path has been set:
* ```make deps```: This will install litex and all its submoduled repositories in a virtual environment with our forked litex and litedram repositories containing our BIST designs. To use the litex version setup in this virtual environment, run ```source env.sh```.
* ```make build```: This will setup litex and all the submodules as described above and use Litex to generate a bitstream located in build>antmicro_datacenter_ddr4_test_board>gateware. 
* ```make load```: Only to be used after the bitstream has been generated, this will load the bitstream to the board. (Make sure the board is plugged in.)

Note: If switching branches, run ```make clean``` beforehand to deinit the submodules.

Things to note about this SoC:
* 0xf0003800 is the ecc_enable register (should be 1 by default, should remain 1 the entire test to enable error correction in ecc reads)
* 0xf0003804 is the ecc_clear register. If this is set high, the sec/ded error counts will clear to 0.
* 0xf0003808 is the ecc_sec_error counter.
* 0xf000380c is the ecc_ded_error counter.
