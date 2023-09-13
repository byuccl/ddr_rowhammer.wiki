### Linux on Litex
To this repository, all we added was a section to the [make.py](https://github.com/tr-rocks/linux-on-litex-vexriscv/blob/80318f0a16c38ad1fac89b84655f21877efee304/make.py) in the main directory:

```
+# Antmicro DatacenterDDR4 -----------------------------------------------------------------------------------
+
+class DatacenterDDR4(Board):
+    soc_kwargs = {"l2_size" : 8192} # Use Wishbone and L2 for memory accesses.
+    def __init__(self):
+        from litex_boards.targets import antmicro_datacenter_ddr4_test_board
+        Board.__init__(self, antmicro_datacenter_ddr4_test_board.BaseSoC, soc_capabilities={
+            # Communication
+            "serial",
+            "ethernet",
+            # Storage
+            "sdcard",
+        })
+

```
```
 supported_boards = {
+    
+    # Antmicro
+    "datacenter"                  : DatacenterDDR4,
+    
     # Xilinx
     "acorn"                       : Acorn,
     "acorn_pcie"                  : AcornPCIe,
```

We found out, after a time of debugging, that the line ```soc_kwargs = {"l2_size" : 8192}``` was necessary to add in a Wishbone Cache as the DRAM didn't support byte-enabled writing, talked about in [this issue](https://github.com/enjoy-digital/litex/issues/1652).

### LiteX

One necessary change made to litex was in [litex>litex>soc>integration>soc.py](https://github.com/byuccl/litex/blob/ecc-build/litex/soc/integration/soc.py) where, on line 1475, we added the import for the ecc module:
```
from litedram.frontend.ecc import LiteDRAMNativePortECC
```
and on lines 1609-1629, a new port was created and connected to the controller via this module:
```
        if connect_main_bus_to_dram:
            # Request a LiteDRAM native port.
            ecc_port = sdram.crossbar.get_port()

            ###################################
            # Add ecc here
            ###################################

            port = LiteDRAMNativePort(
                mode=ecc_port.mode,
                address_width=ecc_port.address_width, # Round to nearest power of 2.
                data_width=2**int(log2(ecc_port.data_width)),
            )

            self.submodules.port_ecc = LiteDRAMNativePortECC(
                port, ecc_port,
            )

            ###################################

            port.data_width = 2**int(log2(port.data_width)) # Round to nearest power of 2.
```
Below this section of code, at line 1636, is where the wishbone cache is connected to this created port. 

The ECC module included CSR registers holding an SEC error count and a DED error count, and a register to reset both of them. These weren't included in the first ecc build because of an error I could not find documentation for: there are two ways to add a submodule to the code, this way: ```self.submodules += newmodule``` and this way: ```self.submodules.newmodule_name = newmodule``` and for whatever reason, the CSR registers were not included with the first way mentioned, which is the first way I tried.

Another necessary change in LiteX was in the C program initializing the DRAM, in [litex>litex>soc>software>liblitedram>accessors.c](https://github.com/byuccl/litex/blob/ecc-build/litex/soc/software/liblitedram/accessors.c) on line 126, to comment out the argument "defined(SDRAM_PHY_WRITE_LEVELING_CAPABLE)" (and the file next to it, [accessors.h](https://github.com/byuccl/litex/blob/ecc-build/litex/soc/software/liblitedram/accessors.h), on line 62): 
```
#if defined(SDRAM_PHY_BITSLIPS) //&& defined(SDRAM_PHY_WRITE_LEVELING_CAPABLE)
```
For a little while, our antmicro databoard was not initializing the DRAM; it was failing the writing/reading tests when handling addresses with the processor. The first change we tried was changing the phy module from "A7DDRPHY" to "K7DDRPHY", however this resulted in Vivado errors for this board as the argument ```with-odelay``` was set to true; from what I remember, there weren't enough pins to support odelay. Eventually we found after adding the argument ```write_latency_calibration = True``` to the phy module in the [target for this board](https://github.com/byuccl/ddr_rowhammer/blob/ecc_build/beam-test/soc/target/antmicro_datacenter_ddr4_test_board.py) and commenting out the define statements above, the DRAM initialized and passed the reading/writing tests.

### LiteDRAM

No necessary changes were made in LiteDRAM. There was an entire synch block with CSR registers added to the [ecc module](https://github.com/byuccl/litedram/blob/0e557a68a67b521fdef76f17cb7078e5e12c2124/litedram/frontend/ecc.py) (from line 193 to the end) for debugging the ecc functionality; however, these were not used for the experiment. They held the last address read and written to the DRAM along with registers holding the ecc-encoded data and non-ecc encoded data for comparison, and a register holding a high value if a reading or writing transaction had occured.

### Other changes (not added to the actual experiment)

These changes were made for debugging, and will build if you run the target with the argument ```--with_ecc_debug```. These were not added to the program for the radiation experiment. 
In the LiteDRAM repo for debugging, in ecc_test.py ([litedram>frontend>ecc_test.py](https://github.com/byuccl/litedram/blob/0e557a68a67b521fdef76f17cb7078e5e12c2124/litedram/frontend/ecc_test.py)), I added a BIST to use ports to write and read from the DRAM through the provided DMA and its protocol. In the [target file](https://github.com/byuccl/ddr_rowhammer/blob/ecc_build/beam-test/soc/target/antmicro_datacenter_ddr4_test_board.py) on lines 123-185, I created four ports connected to the controller, 2 for reading and 2 for writing (one of each with the ECC encoding and one of each without). The BIST in LiteDRAM had ports to store the Data pattern and signals to start the writing and reading state machines. Four commands were added to write and read ecc-encoded and non-ecc-encoded data to the DRAM. The code to add the commands to the c program are in [litex>litex>soc>software>bios>cmds>cmd_litedram.c](https://github.com/byuccl/litex/blob/ecc-build/litex/soc/software/bios/cmds/cmd_litedram.c) under the comment ```Added functions```, and the code to use the commands to manipulate the registers are in [litex>litex>soc>software>liblitedram>ecctest.c.](https://github.com/byuccl/litex/blob/ecc-build/litex/soc/software/liblitedram/ecctest.c) 