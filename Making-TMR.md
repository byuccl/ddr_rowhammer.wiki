# Building a TMR design

## Nexys Video Board

1. Create the base VexRISCV project and make sure it works. This project will have the original files for the TMR process.
   * This is the original project created by litex. When the bit-stream is built, the files necessary for the TMR process are found in the `build` directory, automatically created in the location where the executable was run. Specifically, the files are found in ```build>digilent_nexys_video>gateware```, where the Vivado project is located. Make sure these files exist before moving on to the next steps.
   * When generating the project with Litex, we found that the edif file used a LUT with a clock, triplicating this and causing an error in the final implementation step. To fix this, in the main verilog file at the top, delete the first parameter text: `(* dont_touch = "true" *)`, then run synthesis, open synthesized design, then file>export>export netlist and 'ok')
   * **MJW**: I modified the lib.py file to not triplicate the inferred LUT for the clock (need to commit this to the repository)
   * The clock frequency may be too high for TMR. The default sys clock frequency is 100 MHz. This can be changed with the `--sys-clk-freq SYS_CLK_FREQ` flag
1. Create a base new directory; this will eventually hold everything you need for the TMR project.
   * **MJW**: I created a new virtual environment just to keep my main python installation clean
1. Copy the `.xdc` file for the original ddr project, and place it into into this directory (this will be modified for TMR - should rename it to indicate TMR)
1. In a linux terminal, run `pip install spydrnet networkx`
1. Download this zip file, place in this new base directory created, and extract it into this base directory: 
[spydrnet-shrec-master.zip](https://github.com/byuccl/ddr_rowhammer/files/9531150/spydrnet-shrec-master.zip)
   * (Make sure the folder spydrnet-shrec-master isn't contained in another folder of a similar name.)
   * **TODO**: Figure out which commit this relates to so we can extract from a commit rather than a zip file
1. Also obtain the python scripts ['generate_tmr_edifs.py' and 'lib.py' and put these in the directory.](https://github.com/byuccl/ddr_rowhammer/files/9531149/pythonscripts.zip)
1. Clone this repository into the directory: https://github.com/byuccl/spydrnet-tmr
   * `git clone git@github.com:byuccl/spydrnet-tmr.git`
1. Create two new folders in the directory, called 'input_edifs' and 'output_edifs'. (This MUST be spelled this way; check for exact spelling.)
1. In the linux terminal, navigate into the repo 'spydrnet-tmr' and run the command `pip install -e .`.
   * **TODO**: Why is `-e` needed on some systems?
1. Navigate out of this repo and into the repo 'spydrnet-shrec-master', run `pip install -e.` again (note that networkx is needed for this)
1. Obtain either the .edf or .edn file for your project and place in the 'input_edifs' folder.  
   * This will need to be created by opening the project in Vivado. Open Vivado, then File>checkpoint>open, then open your project's .dcp file (in build>board_name>gateware if using litex),
   * File>Export>Export Netlist and hit 'ok'. A .edn file should be near your project folder
1. Now, in the linux terminal again, navigate to the original directory you created and run `python3 ./generate_tmr_edifs.py`. This may take a while.
1. Once done, create a new, separate directory to place a new Vivado project in. Open Vivado and create a new project.
   * Name it something like <board_name>_tmr.
   * Select the location of the project to be in this new directory.
   * Select Post-synthesis project
   * When it asks for a Netlist source, add the .edf file **from the output_edifs folder.**
   * Add an xdc file as a constraint (from the original copied .xdc file)
   * Select the correct part: `xc7a200tsbg484-1`
1. Modify the .xdc file as described below:

(Litex generates an xdc file with the line:

```
set_clock_groups -group [get_clocks -include_generated_clocks -of [get_nets sys_clk]] -group [get_clocks -include_generated_clocks -of [get_nets main_clkin]] -asynchronous
```
   
This needs to be replicated twice, with sys_clk renamed to sys_clk_TMR_X (0-2) for each of them, as well as main_clkin renamed to main_clkin_TMR_0. Ex:

```
set_clock_groups -group [get_clocks -include_generated_clocks -of [get_nets sys_clk_TMR_0]] -group [get_clocks -include_generated_clocks -of [get_nets main_clkin_TMR_0]] -asynchronous

set_clock_groups -group [get_clocks -include_generated_clocks -of [get_nets sys_clk_TMR_1]] -group [get_clocks -include_generated_clocks -of [get_nets main_clkin_TMR_0]] -asynchronous

set_clock_groups -group [get_clocks -include_generated_clocks -of [get_nets sys_clk_TMR_2]] -group [get_clocks -include_generated_clocks -of [get_nets main_clkin_TMR_0]] -asynchronous
```

13. With the project created, run implementation and generate the bitstream. Once this finishes, go to File>Export>Export Bitstream File. Name it and save it somewhere memorable.

    (If the project doesn't meet timing restraints, try rerunning implementation with the Extra Timing Opt stragegy: Go to tools>settings>Implementation and under the heading Settings where it says 'Strategy:', select Performance_ExtraTimingOpt..., then hit 'apply', then 'ok' and run Implementation)

## Antmicro Data Center Board

1. Create the base VexRISCV project and make sure it works. This project will have the original files for the TMR process.
   * This is the original project created by litex. When the bit-stream is built, the files necessary for the TMR process are found in the `build` directory, automatically created in the location where the executable was run. Specifically, the files are found in ```build>antmicro_datacenter_ddr4_test_board>gateware```, where the Vivado project is located. Make sure these files exist before moving on to the next steps.
   * The clock frequency may be too high for TMR. The default sys clock frequency is 100 MHz. This can be changed with the `--sys-clk-freq SYS_CLK_FREQ` flag
1. Create a base new directory; this will eventually hold everything you need for the TMR project.
   * **MJW**: I created a new virtual environment just to keep my main python installation clean
1. Copy the `.xdc` file for the original ddr project, and place it into this directory (should rename it to indicate TMR)
1. In a linux terminal, run `pip install spydrnet networkx`
1. Download this zip file, place in this new base directory created, and extract it into this base directory: 
[spydrnet-shrec-master.zip](https://github.com/byuccl/ddr_rowhammer/files/9531150/spydrnet-shrec-master.zip)
   * (Make sure the folder spydrnet-shrec-master isn't contained in another folder of a similar name.)
   * **TODO**: Figure out which commit this relates to so we can extract from a commit rather than a zip file
1. Also obtain the python scripts ['generate_tmr_edifs.py' and 'lib.py' and put these in the directory.](https://github.com/byuccl/ddr_rowhammer/files/9531149/pythonscripts.zip)
   * If using the antmicro databoard, make some changes to lib.py: Add the following arguments to the variable "hinstances_to_replicate", a python list on line 28: 'OBUFT', 'PLLE2_ADV' and remove 'IDELAYCTRL'
1. Clone this repository into the directory: https://github.com/byuccl/spydrnet-tmr
   * `git clone git@github.com:byuccl/spydrnet-tmr.git`
1. Create two new folders in the directory, called 'input_edifs' and 'output_edifs'. (This MUST be spelled this way; check for exact spelling.)
1. In the linux terminal, navigate into the repo 'spydrnet-tmr' and run the command `pip install -e .`.
   * **TODO**: Why is `-e` needed on some systems?
1. Navigate out of this repo and into the repo 'spydrnet-shrec-master', run `pip install -e.` again (note that networkx is needed for this)
1. Obtain either the .edf or .edn file for your project and place in the 'input_edifs' folder.  
   * This will need to be created by opening the project in Vivado. Open Vivado, then File>checkpoint>open, then open your project's .dcp file (in build>board_name>gateware if using litex),
   * File>Export>Export Netlist and hit 'ok'. A .edn file should be near your project folder
1. Now, in the linux terminal again, navigate to the original directory you created and run `python3 ./generate_tmr_edifs.py`. This may take a while.
1. Once done, create a new, separate directory to place a new Vivado project in. Open Vivado and create a new project.
   * Name it something like <board_name>_tmr.
   * Select the location of the project to be in this new directory.
   * Select Post-synthesis project
   * When it asks for a Netlist source, add the .edf file **from the output_edifs folder.**
   * Add an xdc file as a constraint (from the original copied .xdc file) -- There is a chance that there would be critical warnings from the clock after the implementation, comment out the lines that create the clk with eth. If you are using the linux-on-litex version, then comment out lines 853 - 861
   * Select the correct part: `xc7k160tffg676-1`
1. With the project created, run implementation and generate the bitstream. Once this finishes, go to File>Export>Export Bitstream File. Name it and save it somewhere memorable.

    (If the project doesn't meet timing restraints, try rerunning implementation with the Extra Timing Opt stragegy: Go to tools>settings>Implementation and under the heading Settings where it says 'Strategy:', select Performance_ExtraTimingOpt..., then hit 'apply', then 'ok' and run Implementation)
