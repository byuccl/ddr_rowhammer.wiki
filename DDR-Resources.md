# DDR Resources

This page contains links for helpful information about DRAM and DDR Controllers

* [DRAM Introduction](https://www.allaboutcircuits.com/technical-articles/introduction-to-dram-dynamic-random-access-memory/): Brief overview of DDR basics from allaboutcircuits.com. Info on basic DRAM cell, organization of DRAM chip, and modules.
* [Executing DRAM Commands](https://www.allaboutcircuits.com/technical-articles/executing-commands-memory-dram-commands/): Describes the commands used to control and interact with DRAM.
* [High-Performance DRAM System Design Constraints and Considerations](http://drum.lib.umd.edu/bitstream/1903/11269/1/Gross_umd_0117N_11844.pdf): Joseph G. Gross MS thesis, University of Maryland, College Park. See particularly Chapters 2-4.
* [Synchronous Dynamic Random-Access Memory (SDRAM)](https://en.wikipedia.org/wiki/Synchronous_dynamic_random-access_memory)
* [Wikipedia DDR2 article](https://en.wikipedia.org/wiki/DDR2_SDRAM)
* Paper from Tim: [A Write-Buffer Scheme to Protect Cache
Memories Against Multiple-Bit Errors](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=9857910)
* DDR4 SDRAM
  * [Understanding the Basics](https://www.systemverilog.io/ddr4-basics)
  * [Initialization, Training and Calibration](https://www.systemverilog.io/ddr4-initialization-and-calibration)
  * [Understanding Timing Parameters](https://www.systemverilog.io/understanding-ddr4-timing-parameters)
  * [Timing Parameters Cheat Sheet](https://www.systemverilog.io/ddr4-timing-parameters-cheatsheet)
* [Micron Data for mt41k128 (Arty 7 board)](https://www.micron.com/products/dram/ddr3-sdram/part-catalog/mt41k128m16jt-125) 256MB DDR3L SDRAM
* [Arty Board home page](https://digilent.com/shop/arty-a7-artix-7-fpga-development-board/)
* [PG160](https://docs.xilinx.com/v/u/en-US/pg150-ultrascale-memory-ip): Xilinx Mig IP documentation (has a lot of interesting and helpful tutorial information)
* Simulation Tools
  * DRAMsim3: a Cycle-accurate, Thermal-Capable DRAM Simulator ([Paper](https://doi.org/10.1109/LCA.2020.2973991)) ([GitHub](https://github.com/umd-memsys/DRAMsim3))
  * DRAMSim2: A Cycle Accurate DRAM Simulator ([Paper](https://doi.org/10.1109/L-CA.2011.4)) ([GitHub](https://github.com/umd-memsys/DRAMSim2))

## Definitions
  * **SDR**: Single Data Rate SDRAM
  * **DDR**: Double-Data Rate SDRAM
  * **QDR**: Quad-Data Rate
  * **DFI**: [DDR PHY Interface](https://www.ddr-phy.org/)
  * **RPC**: Reduced Pin Count DDR
  * **SPD**: [Serial Presence Detect](https://en.wikipedia.org/wiki/Serial_presence_detect)
  * **SIMM**: Single in-line memory modules
  * **DIMM**: [Dual In-line Memory Module](https://en.wikipedia.org/wiki/DIMM)
  * **SO-DIMM**: Small size DIMM (used in laptops)
  * **CSR**: Control-Status Register


## DFI
* **Standard:** https://www.ddr-phy.org/
* **5.1:** [DDR_PHY_Interface_Specification_v5_1.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872954/DDR_PHY_Interface_Specification_v5_1.pdf)
* **5.0pre:** [DDR_PHY_Interface_Specification_v5_0.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872955/DDR_PHY_Interface_Specification_v5_0.pdf)
* **4.0:** [DDR_PHY_Interface_Specification_v4_0.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872956/DDR_PHY_Interface_Specification_v4_0.pdf)
* **3.1:** [DDR_PHY_Interface_Specification_v3_1.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872957/DDR_PHY_Interface_Specification_v3_1.pdf)
* **3.0:** [DDR_PHY_Interface_Specification__v3_0.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872958/DDR_PHY_Interface_Specification__v3_0.pdf)
* **2.1:** [DDR_PHY_Interface_Specification_v2_1_1.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872959/DDR_PHY_Interface_Specification_v2_1_1.pdf)
* **2.0:** [ddr_phy_interface_spec_v2_0_7April2008.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872960/ddr_phy_interface_spec_v2_0_7April2008.pdf)
*  **1.0:** [DEN003973_Rev1_7_DFI-Specification.pdf](https://github.com/byuccl/ddr_rowhammer/files/8872961/DEN003973_Rev1_7_DFI-Specification.pdf)
