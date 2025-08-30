## Presentation

[LiteDRAM Modified BIST Documentation.pptx](https://github.com/byuccl/ddr_rowhammer/files/11739407/LiteDRAM.Modified.BIST.Documentation.pptx)

### Running BIST automatically

The following are Python Scripts that send commands to the FPGA boards and run our BIST for the DRAM chips automatically for each FPGA board.

[File for the Nexys4DDR](https://github.com/byuccl/ddr_rowhammer/blob/refresh_change/beam-test/test_scripts/refresh_plotter_nexys4ddr.py)

[File for the Nexys Video](https://github.com/byuccl/ddr_rowhammer/blob/refresh_change/beam-test/test_scripts/refresh_plotter_nexysvideo.py)

[File for Antmicro Datacenter DDR4 Tester](https://github.com/byuccl/ddr_rowhammer/blob/refresh_change/beam-test/test_scripts/refresh_plotter_antmicro.py)

### Bit Comparison Between BIST and Row Hammer Tester Automation Scripts (Current Files)

The following are python scripts that take log files from the row hammer tester and compare them to the output of the BIST log files.

Mostly the "LOG_FILE_STRINGS" variable just has to be adjusted, depending on where the scripts from the refresh tests are located. 

[Nexys4DDR Ir](https://github.com/byuccl/ddr_rowhammer/blob/refresh_change/beam-test/test_scripts/getAllErrorBitsFromRW_nexys4ddr.py)

[Nexys4DDR Nonir](https://github.com/byuccl/ddr_rowhammer/blob/refresh_change/beam-test/test_scripts/getAllErrorBitsFromRW_nexys4ddr_nonir.py)

[Nexys Video Ir](https://github.com/byuccl/ddr_rowhammer/blob/refresh_change/beam-test/test_scripts/getAllErrorBitsFromRW_nexys_video_ir.py)

[Nexys Video NonIr](https://github.com/byuccl/ddr_rowhammer/blob/refresh_change/beam-test/test_scripts/getAllErrorBitsFromRW_nexys_video_nonir_whatthecrap_TBC_.py)

## BIST commands

Most of these are documented in the presentation in the link above.

```sdram_bist_pat <value>```

It is assumed that the width of the DRAM controller is a multiple of 32 bits. 
The value set here is concatenated to fit the width of the memory controller. 
It controls both what values to write when writing data to the DRAM and what values to check when reading from it.

```
sdram_bist_writer <beginning_address> <length>
beginning address : Starting address
length : Length of burst writes to write
```

Using the data pattern set by sdram_bist_pat, this command specifies a range of addresses from beginning address to beginning address + length to write to.

```
sdram_bist_reader <beginning_address> <length> <max_error_out>
beginning address : Starting address
length : Length of burst writes to write
max_error_out: Max number of errors to display (default: 0)
```

Using the data pattern, data is checked and errors are printed out for unmatching data in addresses from a range of addresses from the beginning address to beginning address + length. 
The ```max_error_out``` argument defines the error limit to print out (0 for all errors to be printed).

```
sdram_bist <base> <length> [<max_errors>] [<addr_mode>] [<write_mode>] [<error_break>] [<delay>]
base_addr    : Starting address of BIST
length       : Number of transactions per read write (1 = 40 bits)
max_errors   : Max number of errors to display (default: 0)
addr_mode    : 0=fixed (starts at zero), 1=inc (default: 1)
write_mode   : 0=read_always, 1=write_once_read_always, 2=write_and_read_always (default: 0)
error_break  : 0=dont stop BIST if errors found, 1=stop BIST if errors found (default: 0)
delay        : Number of seconds to delay after each check (default: 0)
```

This command runs the BIST continuously with adjustable settings. There is a bit limit of like 32 bits for each argument.

```sdram_refresh_get```

Outputs the current refresh rate, a tREFI period value.
With the current formula, this value divided by the clock frequency gives tREFI in seconds. 
For example, running this command with the Nexys4DDR could possibly give the value 586.
With the current setting for the Nexys4DDR, this board runs with a clock frequency of 75MHz. 
This gives 586 / 75e6 = 7.82us, which is the standard tREFI value for the DDR2.
We played around with this a bit, and the formula is ultimately [defined here](https://github.com/byuccl/litedram/blob/refresh_change/litedram/core/refresher.py#L143), where ```tREFI``` is the CSR being controlled. 
 
```sdram_refresh_rate <refresh_rate>```

Sets the tREFI period value as defined in the formula above.

## Quick setup

### Setting up our BIST project

1. Clone this repository 
```git clone https://github.com/byuccl/ddr_rowhammer```

2. Run the following commands:
```
cd ./ddr_rowhammer
git checkout refresh_change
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

### About our make file:
1. ```make deps``` runs the following commands:
  * ```python3 -m venv $(PYTHON_VENV)``` where ```PYTHON_VENV = .pyenv```
    * The default name of the virtual environment is .pyenv. All Litex-provided repositories and dependencies (meson and ninja) will be installed in this environment.
  * ```sudo apt install gcc-riscv64-linux-gnu```
    * This default method and riscv toolchain is used in the setup.py script. If using the ```with-sd-card``` argument when generating the bitstream, look at the (wiki instructions for setting up our ecc)[https://github.com/byuccl/ddr_rowhammer/wiki/Instructions-to-setup-our-ECC-designs] for a link to the issue related to the problem we've been having with this argument and a fix for this.
  * ```echo 'alias source=. # So vivado and make work together.' > ./env.sh```
    * We use ```.``` to source both the virtual environment and the settings64.sh in Vivado as is shown below. 
    * We created an env.sh file to eventually simplify sourcing both Vivado and .pyenv.
  * ```echo '. $(PYTHON_VENV)/bin/activate' >> ./env.sh```
    * Source the python environment with env.sh.
  * ```echo ". $(VIVADO_LOCATION)/$(VIVADO_VERSION)/settings64.sh" >> ./env.sh``` where ```VIVADO_LOCATION = /tools/Xilinx/Vivado``` and ```VIVADO_VERSION ?= $$(ls -d $(VIVADO_LOCATION)/*.* | tr / \\n | tail -n 1)```
    * Source settings64.sh in our Vivado location with env.sh. 
  * ```git submodule update --init --recursive dependencies```
    * Update the submodules to match what the project expects by cloning missing submodules, update the working tree of the submodules.
  * ```. ./env.sh && pip install -r ./requirements.txt```
    * Source the virtual environment and install all litex repositories (each repository listed in requirements.txt. Includes meson and ninja).
  * ```cd dependencies/litex-boards/litex_boards/targets/ && rm antmicro_datacenter_ddr4_test_board.py```
  * ```cd dependencies/litex-boards/litex_boards/platforms/ && rm antmicro_datacenter_ddr4_test_board.py```
  * ```cp ./target/antmicro_datacenter_ddr4_test_board.py dependencies/litex-boards/litex_boards/targets/```
  * ```cp ./platform/antmicro_datacenter_ddr4_test_board.py dependencies/litex-boards/litex_boards/platforms/```
    * For now, we have a board executable separate from the litex-boards repository that these commands replace with the one inside. The Linux-on-litex repository will search for and run the antmicro-datacenter executable found in Litex boards when running make.py. Perhaps in the future, fork our own litex-boards repository. 
2. ```make build``` runs everything above and the following commands:
  * ```. ./env.sh; \```
  * ```python $(PYTHON_FLAGS) ./dependencies/litex-boards/litex_boards/targets/$(BUILD_TARGET) --build $(BUILD_FLAGS)``` where ```BUILD_TARGET = antmicro_datacenter_ddr4_test_board.py```. The ```PYTHON_FLAGS``` and ```BUILD_FLAGS``` were used in the past but are currently empty. 
    * Source our virtual environment and generate the bitstream. This will build the bitstream using Vivado, and may take a while.
3. ```make load``` Only should be run after Vivado generates the bitstream. It runs the following commands only:
  * ```. ./env.sh; \```
    ```python $(PYTHON_FLAGS) ./dependencies/litex-boards/litex_boards/targets/$(BUILD_TARGET) --load```
    * Again source the virtual environment and load the generated bitstream onto the board. 
4. ```make clean``` runs the following commands:
  * ```git submodule deinit -f dependencies```
  * ```rm -r .pyenv && rm -r build```
    * Unregister all the submodules by removing the entire ```submodule.$name``` section from .git/config together with their work tree. Remove the virtual environment, and lastly remove the build directory (only exists if the executable to generate the bitstream, in this case litex-boards/targets/antmicro_datacenter_ddr4_test_board.py --build,  was run.)
