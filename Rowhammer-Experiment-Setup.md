This page contains instructions on how to recreate the experiments we used for our data: 

1. Make sure that you setup the rowhammer tester following: [rowhammer tester setup](https://github.com/byuccl/rowhammer-tester/wiki)

2. Build your bitstream to load it on the board using the following steps: <br>
a. Make sure you are in the rowhammer-tester directory, then `source venv/bin/activate` <br>
b. if you are using the DDR4_datacenter_test_board, then `export TARGET=ddr4_datacenter_test_board` and then `make build`. Once its done building, then `make load`<br>
if you are using the nexys video board: `python rowhammer_tester/targets/nexys_video.py --build -- load` <br>
if you are using the nexys4 ddr board: ` python rowhammer_tester/targets/nexys4_ddr.py --build -- load` <br>

3. After successfully building and loading the bit-streams, you will need to make a server to run the tests. Follow [Network Notes](https://github.com/byuccl/ddr_rowhammer/tree/main/beam-test/network_notes) <br>

4. In a new terminal, go to rowhammer_tester/rowhammer_tester/scripts, `export TARGET=NAME_OF_BOARD` then run `python bios_console.py` to initialize the memory. <br>

5. Now to recreate our experiments, run the following command: `python hw_rowhammer.py` <br>
The following is an example command used to rowhammer bank 0 of the DDR4 test board from row 68551 until row 131072, and save the data under antmicro_hw_ir_mem_1_pat_all_0_bank_0_nrows_131072_start_68551 <br>
`python hw_rowhammer.py --read_count 10e6 --pattern all_0 --all-rows --start-row 68551  --nrows 131072 --bank 0 --log-dir ./antmicro_hw_ir_mem_1_pat_all_0_bank_0_nrows_131072_start_68551 --no-refresh`



