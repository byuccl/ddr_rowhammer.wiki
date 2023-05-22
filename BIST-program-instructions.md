1. Clone this repository 
```git clone https://github.com/byuccl/ddr_rowhammer```

2. With the board plugged in, run the following commands:
```
cd ./ddr_rowhammer
git checkout beam-test-changed-bist
cd beam-test/soc
make build
make load
```

3. After the bitstream has loaded, run the command ```litex_term /dev/ttyUSBX```. (press tab to autocomplete, should be the second ttyUSB device that comes up.) Press enter if no ```litex>``` prompt appears.

4. The four commands added are ```sdram_bist_pat <32-bit value>```, ```sdram_bist_writer <length> <beginning_address>```, ```sdram_bist_reader <length> <beginning_address>```, and ```sdram_bist_info```.
* Run ```sdram_bist_pat``` with a pattern for the argument (for example, ```sdram_bist_pat 0xa5a5a5a5```). This value will be duplicated and concatenated to fit the dram data width.
* Run ```sdram_bist_info``` to get the number of bits in the address width and data width.
* Run ```sdram_bist_writer``` to write to whichever addresses you want (for example, ```sdram_bist_writer 0x1f 0xf``` will write the pattern set in sdram_bist_pat to addresses 0xf - 0x1f).
* Run ```sdram_bist_reader``` to check that the data read back matches the data set in ```sdram_bist_pat```. (For example, ```sdram_bist_reader 0xf 0x0``` will check the data in addresses 0xf and 0x0.)