
[Schematic](https://github.com/antmicro/data-center-dram-tester/blob/main/doc/data-center-dram-tester.pdf)

## Memory Module

Micron/MTA18ASF2G72PZ-3G2R1VI (part number [decoder](https://media-www.micron.com/-/media/client/global/documents/products/part-numbering-guide/numsdrammod.pdf?la=en&rev=79e3864cbeac4be190fa3c619a12bddb))
* MT: Micron Technology
* A: DDR4
* 18: Number of die
* A: 1.2V
* SF: FBGA w/Temp Sensor
* 2G72: Module configuration (depth, width): 2G x 72 bits or 2G x 8 bytes (w/ecc) = 16 GB
* P: 288-pin RDIMM
* Z: Commercial temp; Green; 1Rx8, 1Rx4, 2Rx4, 4Rx4, 8Rx4 RDIMM & LRDIMM
* 3G2: DDR4-3200
* R: PCB version

Memory notes:
* Dual rank so we have 72 bits on each side of the DIMM
* https://cmosedu.com/videos/s17/ecg721/DIMMs_for_DDR4.pdf
* RDIMM
* [Datasheet](https://media-www.micron.com/-/media/client/global/documents/products/data-sheet/modules/rdimm/ddr4/asf18c2gx72pz.pdf?rev=6ef1f46c2b2e4e95824c859fd05c01b5)

## Components Impacted by Radiation

* U19 (center)
  * DQ12: 14 (W4)
  * DQ13: 159 (V4)
  * DQ14: 21 (AA4)
  * DQ15: 166 (AB4)
* U18 (left)
  * DQ20: 25 (U1)
  * DQ21: 170 (V2)
  * DQ22: 32 (AB2)
  * DQ23: 177 (AD1)
* U20 (right) 
  * DQ4: 3 (U7)
  * DQ5: 148 (U6)
  * DQ6: 10 (AA5) 
  * DQ7: 155 (AB5)


# Note from Peter

Hi Mike 

the tracking link for the package is https://www.dhl.com/pl-en/home/tracking/tracking-express.html?submit=1&tracking-id=6885873676

It should reach you on Tuesday.  We have packed one Micron/MTA18ASF2G72PZ-3G2R1VI  DDR4 DIMM module that you can use for initial testing.

Best regards 

Peter
