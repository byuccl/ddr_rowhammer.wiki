The wiki page to introduce any new incoming person to information about and tools for our project. Read the guide first before going to the links.

## Essential Principles of the Rowhammer Effect

We have created a [wiki page](https://github.com/byuccl/ddr_rowhammer/wiki/Papers-and-Related-Work) with papers and works we've reviewed. The four papers below are very helpful to know what research has been done on the rowhammer effect. "Flipping Bits in Memory without accessing them" is the first paper written about the rowhammer effect, and the other three are survey papers summarizing research till 2024.

* [Flipping Bits in Memory without accessing them](https://research.ece.cmu.edu/safari/pubs/kim-isca14.pdf)
* [Rowhammer: A Retrospective](https://people.inf.ethz.ch/omutlu/pub/RowHammer-Retrospective_ieee_tcad19-official.pdf)
* [Fundamentally Understanding and Solving Rowhammer](https://arxiv.org/pdf/2211.07613.pdf)
* [Rowhammer Attacks in Dynamic Random-Access Memory and Defense Methods](https://www.mdpi.com/1424-8220/24/2/592)

Additionally, for more on the irradiation of DRAM, see the [wiki page](https://github.com/byuccl/ddr_rowhammer/wiki/Papers-and-Related-Work) under the section "Steve Guertin (from JPL) papers".

## Migen

Migen is a python-based tool meant to improve the Verilog and FHDL design process. The main page for it can be found here:

https://m-labs.hk/gateware/migen/

This page contains a link to Migen's [user guide](https://m-labs.hk/migen/manual/). The user guide contains descriptions of some of the language properties and specifics, and somewhat of an api reference for all of them. Under that are links to tutorials that cover somewhat more than the user guide does. The [tutorial by cr1901](https://www.wdj-consulting.com/blog/migen-port/) has been the most helpful, and the [tutorial](https://m-labs.hk/docs/migen-tutorial.pdf) labelled 'outdated' also has been useful in showing more of the migen designing. Furthermore, the [Migen repository](https://github.com/m-labs/migen) contains example python scripts in the /examples/basic and /examples/sim directories that generate verilog from migen code and show how it is to be simulated, which has also been very helpful.

Just a note, the people behind the Migen project have moved on to the nMigen and Amaranth hdl projects, and nowadays Migen is no longer under development.

## LiteX

LiteX is an open-source SoC and hardware-creating tool mostly written with Migen. It is a series of repositories that, when combined together, can create an entire SoC design from scratch. The Migen repository is included with these. The installation instructions for LiteX can be found [on this wiki page](https://github.com/enjoy-digital/litex/wiki/Installation) or on the [README in the LiteX Repository.](https://github.com/enjoy-digital/litex) 

It is nice to keep all the python-package installations in a python virtual environment. Just create one (```$ python3 -m venv ./venv```) and source it before running the installation instructions.

One of the most helpful guides to understand Migen and LiteX [is on this wiki page, called LiteX-for-Hardware-Engineers.](https://github.com/enjoy-digital/litex/wiki/LiteX-for-Hardware-Engineers) It walks through important principles of Migen and creating an SoC with LiteX. Some parts of this guide are unfinished, however what is finished is very useful.

In LiteX, you will find that many wiki pages have been created and left as TODO's. One completed wiki page amongst these unfinished pages that is **especially important** to read [is here, called Use-LiteScope-To-Debug-A-SoC.](https://github.com/enjoy-digital/litex/wiki/Use-LiteScope-To-Debug-A-SoC). This wiki page is about how to run the provided simulator and ILA when debugging signals. You will Need this if you desire any hope of debugging the signals in your projects. You can find out how to add an extra bridge to your project from [this other completed wiki page, called Use-Host-Bridge-to-control-debug-a-SoC](https://github.com/enjoy-digital/litex/wiki/Use-Host-Bridge-to-control-debug-a-SoC). And yes, it is possible to create two bridges via a single USB device, although not mentioned in this wiki page. Deep in the logs of the IRC chat, on [May 19, 2021](https://libera.irclog.whitequark.org/litex/2022-05-19#32273414), Florent once gave the following instruction:

1. Build the bitstream with the additional argument ```--uart-name=crossover+uartbone```
2. Start the litex server with the command ```litex_server --uart --uart-port=/dev/ttyUSBX```
3. In a new terminal, open the bios (or app you are using) with the command ```litex_term crossover```

NOTE: Using the instructions above results in the message: "WARNING:SoC:crossover+uartbone UART: is deprecated please use --uart-name="crossover" --with-uartbone"
We did talk a bit about using the ```litex_term``` command in the wiki pages below for setting up our BIST. One more useful not-so-easy-to-find README, in which there is a LiteX-provided example app that you can load in place of the default bios, [is here, called  Bare Metal Demo App.](https://github.com/enjoy-digital/litex/tree/master/litex/soc/software/demo)

## FPGA_101

This is a very-useful [user-guided tutorial, called FPGA_101](https://github.com/litex-hub/fpga_101), which walks through creating projects for the nexys4ddr board. It is split into four labs. The first two labs walk through creating a design with Migen, with problems and provided solutions. The third and fourth labs walk through two different ways to create an SoC with LiteX. 

## Litex-boards

This is a repository cloned when installing LiteX. All the boards supported by LiteX have an executable python script in this repository. After sourcing Vivado, go to the litex-boards/litex_boards/targets directory and run any of the scripts with the --build argument to generate a bitstream in the created 'build/<board_name>/hardware' directory. Likewise, use the --load argument to load the bitstream to the board with openocd.

## IRC 

[Here is a very helpful link to the logs of the IRC chat.](https://libera.irclog.whitequark.org/litex) Likewise, [here is a link to the live instructions on the web interface.](https://web.libera.chat) They are with the channel '#litex'. The popular IRC client program seems to be irssi which can be installed via apt: ```$ sudo apt update; sudo apt install irssi```

## BIST setup

We have two branches of the ddr_rowhammer repository active for our radiation experiment in 2023: beam-test-changed-bist, and refresh_change. To set up our BIST, follow the instructions in our [setup wiki.](https://github.com/byuccl/ddr_rowhammer/wiki/Instructions-to-setup-our-BIST-designs) The 'beam-test-changed-bist' branch contains the original BIST we used for the radiation experiment. The 'refresh_change' branch is the same, but we've added commands to change the refresh rate (in clock ck). 

## Rowhammer-Tester

Antmicro has created a [rowhammer-tester](https://github.com/antmicro/rowhammer-tester) using mostly submodules of litex, litedram, and others that they have forked. This allows us to hammer rows on all three boards. Dr. Wirthlin has [forked](https://github.com/byuccl/rowhammer-tester/) this on the byuccl account, and we've added a script to run a bitstream on the nexys video and nexys4ddr boards. [We have a wiki page](https://github.com/byuccl/ddr_rowhammer/wiki/Instructions-to-Setup-the-rowhammer-tester) for setting up this project here. 

## Antmicro Datacenter board

I'm not sure where to post this, but the Antmicro Datacenter board schematic in the pdf on the [data-center-dram-tester](https://github.com/antmicro/data-center-dram-tester) in the doc directory has been updated (as their board has been updated), and the pins no longer match those for the datacenter boards we got from 2023. I'm posting the pdf that matches our board below with the pins here in hopes that yall will find it and it will be useful.

[data-center-dram-tester-current.pdf](https://github.com/byuccl/ddr_rowhammer/files/14528695/data-center-dram-tester-current.pdf)


## Other info

In the past, we were figuring out how to add ecc functionality to the LiteDRAM controller with the VexRiscv_smp processor, and using the program Linux-on-Litex to run it. The wiki page to set this entire project up [is here](https://github.com/byuccl/ddr_rowhammer/wiki/Instructions-to-setup-our-ECC-designs), and everything for that is on the 'ecc-build' branch of the ddr_rowhammer repository. The wiki page to create the TMR of the design [is here.](https://github.com/byuccl/ddr_rowhammer/wiki/Making-TMR) Th was made to help with Andy Wilson's and Ethan Campbell's experiment with improving FPGA performance. 

Also, the BIST we used for the radiation experiment in December 2022 was created with the submodules in the 'beam-test' branch of the ddr_rowhammer repository, and the scripts used to run that experiment are in the beam-test/test_scripts directory of the 'mjw_scripts' branch. The wiki page to set up and run this program on the board [is here.](https://github.com/byuccl/ddr_rowhammer/wiki/Creating-AntMicro-DDR-RowHammer-Project)

## Getting Started

If you are new to Migen, I would start by first reading the [LiteX for Hardware Engineers](https://github.com/enjoy-digital/litex/wiki/LiteX-for-Hardware-Engineers) guide (as Dr. Loyd commented that this is essential reading) and look over the [Migen user guide and tutorials](https://m-labs.hk/gateware/migen/). I would then install Litex and go through the labs of the [fpga_101 tutorial](https://github.com/litex-hub/fpga_101), especially the last two labs. 