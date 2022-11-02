#FPGA Experiment

Some of these steps may be redundant, but this is how to set up everything starting from nothing.

To set up the experiment, from start to finish:

1. Download Litex and replace the Litex repository with the one in our ddr_rowhammer repository. 
[(Litex installation instructions)](https://github.com/enjoy-digital/litex/wiki/Installation). 
2. Run the corresponding executable in litex-boards/litex_boards/targets/ named after the board. Run with arguments --build and, if using openocd, --load. A bitstream will generate.
3. Save the bitstream somewhere for the non-tmr design.
4. Make a TMR design. The vivado xpr file to open the project can be found in the generated build directory: build>(board_name)>gateware>(board_name).xpr. Follow the instructions in the 'Making TMR' section of this wiki.
5. In the pexpect script, change the name of the bitstream to the corresponding name you want to test. Place this bitstream in the JCM.
6. Plug in the board. Connect both USBs from the nexys video to the computer. Connect the JCM to the nexys video via JTAG. Connect the JCM and netbooter to ethernet as well.
7. Run the pexpect script.
