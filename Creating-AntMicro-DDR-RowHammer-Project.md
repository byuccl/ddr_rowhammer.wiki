# DataBoard Bist

The executable to run the bist on the antmicro data center ddr4 test board is in the data_board branch of this ddr_rowhammer repo. 

### Changes

Here are the few changes made to the branch 'data_board' compared to the branch 'beam-test':

1. An SoC for the antmicro data board, similar to the SoC in Litex-boards, is used instead of build_soc.py, called antmicro_datacenter_ddr4_test_board.py, referenced in the makefile.
2. The SoC has two changes: One of the SoC arguments sets cpu_type to minimal. (The default is standard otherwise.) The phy settings now have an argument that takes `write_latency_calibration = True` as well.

### Setup

Here is a brief guide on how to run the BIST on this board from start to finish.

1. Clone this repository, navigate into the repository and checkout the branch data_board. ``` git checkout data_board ```
2. Navigate to /beam-test/soc and run ```make deps```. This makefile does the following:
  - Creates a virtual environment called .pyenv
    - ```python3 -m venv .pyenv```
  - Obtains and extracts the RISCV toolchain
    - ```curl -fSL# https://static.dev.sifive.com/dev-tools/freedom-tools/v2020.08/riscv64-unknown-elf-gcc-10.1.0-2020.08.2-x86_64-linux-ubuntu14.tar.gz > riscv64-unknown-elf-gcc-10.1.0-2020.08.2-x86_64-linux-ubuntu14.tar.gz```
    - ```tar -xzf riscv64-unknown-elf-gcc-10.1.0-2020.08.2-x86_64-linux-ubuntu14.tar.gz --checkpoint=.10000```
    - ```rm riscv64-unknown-elf-gcc-10.1.0-2020.08.2-x86_64-linux-ubuntu14.tar.gz```
  - Creates a shell script called env.sh to initialize environment (to be run with ```source env.sh``` if you want to use this in your current shell). Running this script sources Vivado and the python virtual environment, and adds a path to the riscv toolchain.
  - Installs submodules within the directory /dependencies within the virtual environment, all of which are listed in requirements.txt.
    - ```git submodule update --init --recursive dependencies```
    - ```source ./env.sh && pip install -r ./requirements.txt```
    - Note: Because we have forked the repository Litex and edited its source code, we are using previous commits of other repositories to prevent updates breaking our code.
3. Run the executable to write the bitstream and load the board. Running ```make build``` will write the bitstream, and```make load``` will load it to the board. Alternatively run ```source env.sh``` and ```python antmicro_datacenter_ddr4_test_board.py --build --load```.
4. To start the bist: In the virtual environment, run the command ```litex_term /dev/ttyUSBX```, then ex. you could run```sdram_bist 0x10000 1 0 2```.
  