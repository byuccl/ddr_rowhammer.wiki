The idea of reading DDR mode registers and comparing the values with known, golden values to see if corruption has occurred appears to not be feasible. Traditionally, the DDR mode registers have only been written to with a few exceptions. LPDDRx has had the ability to read back the mode registers with the Mode Register Read (MMR) command, but only 3 of the 24 registers have read-write capability. The others are read only or write only registers (Micron LPDDR4 datasheet). DDR3 and DDR4 added a Multi Purpose Register (MPR) that is readable; however, the regular mode registers (MR0-MR3) are still write only (Micron DDR3/DDR4 datasheets). DFI version 5.1 supports the reading of mode registers, so the limitation seems to be the DRAM devices. Scrubbing is still a possibility, where periodically, the golden mode register values are rewritten to the DRAM devices.

* [DDR PHY Interface Specification v5.1](https://github.com/byuccl/ddr_rowhammer/files/8872954/DDR_PHY_Interface_Specification_v5_1.pdf)

* [DDR4 SDRAM - Initialization, Training and Calibration](https://www.systemverilog.io/ddr4-initialization-and-calibration)

* [Initialization Sequence for DDR SDRAM](https://www.micron.com/-/media/client/global/documents/products/technical-note/dram/tn46_08.pdf)

* [Micron DDR3L SDRAMMT41 datasheet](https://media-www.micron.com/-/media/client/global/documents/products/data-sheet/dram/ddr3/4gb_ddr3l.pdf) (used on Nexys Video)
  * Supports the Mode Register Set (MRS) command to registers MR0-MR3.
  * Has a Multi Purpose Register (MPR) that can be read when enabled through MR3.
  * A selectable, predefined pattern can be read from the MPR.
  * Did not see MPR write capability.

* [Micron DDR4 SDRAMMT datasheet](https://media-www.micron.com/-/media/client/global/documents/products/data-sheet/dram/ddr4/4gb_ddr4_dram.pdf)
  * Supports the Mode Register Set (MRS) command to registers MR0-MR6.
  * Has a Multi Purpose Register (MPR) that can be read or written to; however, the mode registers can only be set (MRS command).

* [Micron LPDDR4/LPDDR4X SDRAM datasheet](https://www.micron.com/-/media/client/global/documents/products/data-sheet/dram/mobile-dram/low-power-dram/lpddr4/z19m_embedded_lpddr4_lpddr4x.pdf)
  * Supports the Mode Register Read (MRR) command.
  * Only 3 of the 24 mode registers are read/writeable.

* [Memories in Computers Part 2: DDR SDRAMs](https://s3.amazonaws.com/suncam/docs/111.pdf)
  * "The Mode Register and Extended Mode Registers of the DDR2 architecture have been replaced by Mode Registers MR0 to MR3 in the DDR3 architecture." (p26 footnote)
  * "In addition to writing to them, the internal mode registers in DDR4 can be read externally. In DDR3 (and previous versions), the mode registers cannot be read externally." (p31)

* [DDR Basics, Register Configurations & Pitfalls](https://www.nxp.com/files-static/training_pdf/VFTF09_AN108.pdf) (slides)

* [How do I read the DRAM's configuration mode registers?](https://support.xilinx.com/s/article/70166)
  * Mode Register Set or Writes (MRS or MRW) are applicable to all supported DDR protocols.
  * Mode Register Reads (MRR) are applicable only to LPDDR3/LPDDR4. (also LPDDR2, from DFI spec example)
  * Multi Purpose Register (MPR) reads and writes are applicable to DDR4.
  * Multi Purpose Register (MPR) reads are applicable to DDR3. (Micron data sheet)
