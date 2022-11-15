Litex and Experiment setup:

1. Clone the byuccl/ddr_rowhammer repository and checkout the branch 'organizing'.
3. Navigate to beamtest/soc/. Check that the provided make file has the version of Vivado that you will use.
3. Run the command 'make all'. For now, the make file will run a command to build and load the bitstream; plug the board into the computer beforehand.
- A python virtual environment will be set up. You can use '. env.sh' to use this environment. Our version of Litex and implemented BIST will be cloned as well as all the submodules of Litex included in the ddr_rowhammer repo. 
4. Save a copy of the bitstream somewhere for the non-TMR design (in build>(board_name)>gateware). 
5. Make a TMR design. The vivado xpr file to open the project can be found in the generated build directory: build>(board_name)>gateware>(board_name).xpr. Follow the instructions in the ['Making TMR'](https://github.com/byuccl/ddr_rowhammer/wiki/Making-TMR) section of this wiki.
6. Use scp to place these bitstreams in the JCM.
7. To simply run the bist once the bitstream has been loaded onto the board, run the command 'Litex_term /dev/ttyUSBX' (where X is replaced with the TTYUSB device number on the computer). If this command is not implemented, alternatively you can run the executable in Type 'help' for a list of commands. The command to start the bist is 'sdram_bist'. Commonly, we've been using a burst length of 0x2000.

![DRAM Writer](https://user-images.githubusercontent.com/83432874/201984452-fbc7e2cd-fb4a-4317-93a6-5829672c5273.png)
![DRAM Reader](https://user-images.githubusercontent.com/83432874/201984655-6d169829-0e8f-4610-b53b-a1aa70c36387.png)



