## Nexys4ddr board

* Clock Rate: 75 MHz

| Wait Time (sec) | Refresh Rate | Refresh Rate (ck) | Errors Writing Ones (Non-Irradiated board) | Errors Writing Zeros (Non-Irradiated board) | Errors Writing Ones (Irradiated board) | Errors Writing Zeros (Irradiated board) |
| ---- | ---------- | -------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| 300  | 7.813 us   | 586            | 0                   | 0                   | 17                  | 13                  |
| 300  | 15.626 us  | 1172           | 0                   | 0                   | 59                  | 50                  |
| 300  | 31.253 us  | 2344           | 0                   | 0                   | 172                 | 172                 |
| 300  | 62.506 us  | 4688           | 0                   | 0                   | 502                 | 504                 |
| 300  | 125.013 us | 9376           | 0                   | 0                   | 1309                | 1325                |
| 300  | 250.026 us | 18752          | 2                   | 1                   | 3546                | 3559                |
| 300  | 500.053 us | 37504          | 44                  | 45                  | 9531                | 9577                |
| 300  | 1.000 ms   | 75008          | 747                 | 838                 | 23825               | 23988               |
| 1200 | 2.000 ms   | 150016         | 6015                | 5954                | 62945               | 63404               |
| 1200 | 4.000 ms   | 300032         | 65591               | 66005               | 224100              | 223160              |
| 1200 | 8.001 ms   | 600064         | 522286              | 511761              | 1097568             | 1101137             |
| 1200 | 16.002 ms  | 1200128        | 2736866             | 2747114             | 3849138             | 3861604             |
| 1200 | 32.003 ms  | 2400256        | 6621875             | 6611223             | 7315331             | 7261782             |
| 7200 | 64.006 ms  | 4800512        | 8263489             | 8265324             | 8291379             | 8288316             |
| 7200 | 128.013 ms | 9601024        | 8386064             | 8385713             | 8385537             | 8386542             |
| 7200 | 256.027 ms | 19202048       | 8389465             | 8388789             | 8389173             | 8389983             |
| 7200 | 512.055 ms | 38404096       | 8390525             | 8389607             | 8391128             | 8391444             | 
| 7200 | 1.024 s    | 76808192       | 8391776             | 8390583             |
| 7200 | 2.048 s    | 153616384      | 8392615             | 8390535             |
| 7200 | 4.096 s    | 307232768      | 8393141             | 8390746             |
| 7200 | 8.193 s    | 614465536      | 8393301             | 8390789             |
| 7200 | 16.386 s   | 1228931072     | 8393483             | 8390819             |
| 7200 | 32.771 s   | 2457862144     | 8393505             | 8390960             |
| 3600 | 65.543 s   | 4915724288     | 8390640             | 8389345             |
| 3600 | 131.086 s  | 9831448576     | 8390638             | 8389348             |
| 3600 | 262.172 s  | 19662897152    | 8390632             | 8389357             |
| 3600 | 524.344 s  | 39325794304    | 8390670             | 8389401             |
| 3600 | 17.478 min | 78651588608    | 8390707             | 8389382             |
| 3600 | 34.956 min | 157303177216   | 8390640             | 8389366             |


* There are regions of addresses in the DRAM that are notably resistant to losing zeros and ones and regions which were not (one bit flip every 4096 addresses vs a few bit flips every other address). To test for these regions, the DRAM was written entirely with ones (and later on, in a second test, entirely with zeros) with a refresh rate of 512 ms. After two hours of waiting, the refresh rate was reset to 7.8us and a read command was sent, and all the errors seen by the BIST were printed out. The following are the general regions of addresses non-resistant to losing bits (a few bit flips every other address). 

### Irradiated Board
| Regions of Addresses Non-Resistant to Losing Ones | Regions of Addresses Non-Resistant to Losing Zeros |
| ------------------------------------------------- | -------------------------------------------------- |
| 0x158000 - 0x2a7fff                               | 0x000000 - 0x157fff                                |
| 0x400000 - 0x557fff                               | 0x2a804b - 0x3fff64                                |
| 0x6a8000 - 0x7cb1c3                               | 0x558087 - 0x6a7f69                                |
| 0x7cb389 - 0x7fffff                               | 0x7cb200 - 0x7cb2ff                                |
| 0x958000 - 0xaa7fb5                               | 0x800000 - 0x957fb2                                |
| 0xc000ab - 0xd57f91                               | 0xaa8071 - 0xbfffff                                |
| 0xea80f1 - 0xea8177                               | 0xd58000 - 0xea7f33                                |
| 0xea82b9 - 0xf18fff                               | 0xf19000 - 0xf1907e                                |
| 0xf19100 - 0xffffff                               |   

![image](https://github.com/byuccl/ddr_rowhammer/assets/83432874/770bbf5f-4ef7-40c9-a0bf-954cc42ad0c9)
![image](https://github.com/byuccl/ddr_rowhammer/assets/83432874/54b3f88b-da6f-4569-851e-4ff4970addee)

                                                 |


### Refresh Rates 7.813 us - 1.000 ms (586-75008 ck) Non-Irradiated Board

![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/4678b901-42cc-43a4-a328-dc288951955a)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/08b8963c-7379-4f3a-a777-a58be38007ce)

### Refresh Rates 7.813 us - 1.000 ms (586-75008 ck)  Irradiated Board

![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/768316c8-28c1-4193-a248-414e1824617f)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/8d0b482d-3d88-4119-bce6-bb6672387012)

### Refresh Rates 2.000 ms - 16.002 ms (150016-1200128 ck) Non-irradiated Board (Errors x1,000,000)

![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/59b86aff-ba21-4f2b-97fa-aaed9988cf8d)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/52b78e54-29ff-4ccd-9ed8-ffeb084c5485)

### Refresh Rates 2.000 ms - 16.002 ms (150016-1200128 ck) Irradiated Board (Errors x1,000,000)

![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/fdc0be16-39f9-43bd-bbc9-d48e9ff4414c)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/0b13ffa3-39d5-49e3-8b57-3e883b85db55)

### Refresh Rates 64.006 - 256.027 ms ms (4800512-19202048 ck) Non-irradiated Board (Errors x1,000,000)

![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/01ac6a37-9436-445f-86ce-e91141aaa650)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/a898dfec-0e33-40b5-8c5d-615003fa2571)

### Refresh Rates 32.003 - 256.027 ms ms (2400256-19202048 ck) Irradiated Board (Errors x1,000,000)

![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/0145a91d-3c1e-4757-a024-be677ff39669)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/fec4ba5b-bd3b-4463-99ab-6150e4f895a4)


## Rowhammer errors

* This test was performed by first performing a write, then read to validate the bits. The refresh operation was disabled for the time that a row was hammered, and two row pairs were accessed 10e6 times (ex. row 1 and 3 for the first pair, row 2 and 4 for the second, and so on). The used setting writes single word patterns of 0xaaaaaaaa to the DRAM. This chart displays the total bits flipped for the first hundred rows while running this test on the irradiated and non-irradiated boards.

* Command run on the rowhammer tester: ``` python hw_rowhammer.py --nrows 512 --read_count 10e6 --pattern 01_in_row --all-rows --nrows 8192 --no-refresh ```

### Non-irradiated board

| Rows accessed | Row number and Error count       | Rows accessed | Row number and Error count       |
| ------------- | -------------------------------- | ------------- | -------------------------------- |
| 0, 2          | (3, 3), (2084, 1)                | 50, 52        | (51, 13)                         | 
| 1, 3          | (2, 27)                          | 51, 53        | (50, 4), (52, 14)                | 
| 2, 4          | (3, 16), (5, 4)                  | 52, 54        | (53, 12), (55, 2)                | 
| 3, 5          | (2, 10), (4, 29)                 | 53, 55        | (52, 4), (54, 26)                |
| 4, 6          | (5, 13), (7, 2)                  | 54, 56        | (55, 2), (57, 5)                 |
| 5, 7          | (4, 8), (6, 28)                  | 55, 57        | (54, 7), (56, 5)                 |
| 6, 8          | (7, 2), (9, 4)                   | 56, 58        | (57, 24), (59, 4)                |
| 7, 9          | (6, 7)                           | 57, 59        | (56, 5), (58, 12)                |
| 8, 10         | (9, 14), (11, 2)                 | 58, 60        | (59, 29), (61, 2)                |
| 9, 11         | (10, 10),                        | 59, 61        | (58, 3), (60, 12)                |
| 10, 12        | (11, 16), (13, 7)                | 60, 62        | (61, 20), (63, 2)                |
| 11, 13        | (10, 1), (12, 5)                 | 61, 63        | (60, 3), (62, 14)                |
| 12, 14        | (13, 23), (15, 5)                | 62, 64        | (63, 2), (65, 3)                 |
| 13, 15        | (12, 1), (14, 5)                 | 63, 65        | (62, 3), (64, 6)                 |
| 14, 16        | (15, 5), (17, 1)                 | 64, 66        | (65, 10), (67, 3)                |
| 15, 17        | (14, 1), (16, 3)                 | 65, 67        | (64, 6), (67, 29)                |
| 16, 18        | (17, 9)                          | 66, 68        | (67, 15), (69, 3)                |
| 17, 19        | (16, 3), (18, 17)                | 67, 69        | (66, 5), (68, 33)                |
| 18, 20        | (19, 3)                          | 68, 70        | (69, 12), (71, 3)                |
| 19, 21        | (18, 3), (20, 12)                | 69, 71        | (68, 9), (70, 36)                |
| 20, 22        | (21, 4)                          | 70, 72        | (71, 3), (73, 2)                 |
| 21, 23        | (20, 1), (22, 8)                 | 71, 73        | (70, 7), (72, 2)                 |
| 22, 24        | (25, 3)                          | 72, 74        | (73, 23), (75, 5)                |
| 23, 25        | (24, 1)                          | 73, 75        | (72, 1), (74, 8)                 |
| 24, 26        | (25, 14), (27, 2)                | 74, 76        | (75, 25), (77, 4)                |
| 25, 27        | (24, 1), (26, 6)                 | 75, 77        | (74, 1), (76, 14)                |
| 26, 28        | (27, 16), (29, 8)                | 76, 78        | (77, 22), (79, 6)                |
| 27, 29        | (28, 8)                          | 77, 79        | (76, 2), (78, 10)                |
| 28, 30        | (29, 25), (31, 2)                | 78, 80        | (79, 6), (81, 1)                 |
| 29, 31        | (28, 4), (30, 10)                | 79, 81        | (78, 1), (80, 3)                 |
| 30, 32        | (31, 2), (33, 2)                 | 80, 82        | (81, 9), (83, 5)                 |
| 31, 33        | (30, 1), (32, 6)                 | 81, 83        | (80, 3), (82, 31)                |
| 32, 34        | (33, 14)                         | 82, 84        | (83, 15), 85, 3)                 |
| 33, 35        | (32, 6), (34, 12)                | 83, 85        | (82, 4), (84, 40)                |
| 34, 36        | (35, 5), (37, 1)                 | 84, 86        | (85, 13), (87, 3)                |
| 35, 37        | (34, 3), (36, 27)                | 85, 87        | (84, 12), (86, 26)               |
| 36, 38        | (37, 9), (39, 2)                 | 86, 88        | (87, 3), (89, 5)                 |
| 37, 39        | (36, 2), (38, 24)                | 87, 89        | (86, 4), (88, 2)                 |
| 38, 40        | (39, 3), (41, 1)                 | 88, 90        | (89, 34), (91, 3)                |
| 39, 41        | (38, 7), (40, 4)                 | 89, 91        | (88, 2), (90, 13)                |
| 40, 42        | (41, 15), (43, 3)                | 90, 92        | (91, 25), (93, 8)                |
| 41, 43        | (40, 4), (42, 6)                 | 91, 93        | (90, 5), (92, 12)                |
| 42, 44        | (43, 18), (45, 4)                | 92, 94        | (93, 25), (95, 6)                |
| 43, 45        | (42, 2), (44, 13)                | 93, 95        | (92, 1), (94, 13)                |
| 44, 46        | (45, 27), (47, 6)                | 94, 96        | (95, 6), 97, 3)                  |
| 45, 47        | (44, 2), (46, 13)                | 95, 97        | (94, 3), (96, 5)                 |
| 46, 48        | (47, 5), (49, 2)                 | 96, 98        | (97, 16), (99, 1)                |
| 47, 49        | (46, 1), (48, 5)                 | 97, 99        | (96, 5), (98, 38)                |
| 48, 50        | (49, 16), (51, 3)                | 98, 100       | (99, 11), (101, 2)               |
| 49, 51        | (48, 5), (50, 20)                | 99, 101       | (98, 7), (100, 22)               |

**Total error count: 1706**
 
### Irradiated board

* Running this same command resulted in a bunch of consistent low-retention-related errors. I listed the number of errors by each accessed row regardless, and listed the consistent bits that flipped next to this chart.



| Rows accessed | Relevant Row number and Error count       | Rows accessed | Relevant Row number and Error count       |
| ------------- | ----------------------------------------- | ------------- | ----------------------------------------- |
| 0, 2          | (1, 4)                           | 50, 52        | (51, 7), (53, 1)                 | 
| 1, 3          | (0, 4), (2, 10)                  | 51, 53        | (50, 1), (52, 2)                 | 
| 2, 4          | (1, 1), (3, 5), (5, 3)           | 52, 54        | (53, 3)                          | 
| 3, 5          | (2, 2), (4, 9), (6, 1)           | 53, 55        | (52, 1), (54, 10)                |
| 4, 6          | (5, 10)                          | 54, 56        | (57, 2)                          |
| 5, 7          | (6, 6)                           | 55, 57        | (54, 1)                          |
| 6, 8          | (5, 1), (7, 1)                   | 56, 58        | (57, 6), (59, 1)                 |
| 7, 9          | (6, 2)                           | 57, 59        | (58, 5)                          |
| 8, 10         | (9, 4), (11, 2)                  | 58, 60        | (59, 12), (61, 1)                |
| 9, 11         | (10, 3),                         | 59, 61        | (58, 1), (60, 7)                 |
| 10, 12        | (11, 9), (13, 3)                 | 60, 62        | (61, 4)                          |
| 11, 13        | (12, 6)                          | 61, 63        | (60, 1), (62, 7)                 |
| 12, 14        | (11, 1), (13, 5), (15, 2)        | 62, 64        | (65, 1)                          |
| 13, 15        | (14, 5)                          | 63, 65        | (64, 2)                          |
| 14, 16        | (13, 1), (15, 2), (17, 1)        | 64, 66        | (65, 3), (67, 1)                 |
| 15, 17        | (14, 2)                          | 65, 67        | (64, 2), (66, 9), (68, 1)        |
| 16, 18        | (17, 2), (19, 1)                 | 66, 68        | (67, 1),                         |
| 17, 19        | (18, 4)                          | 67, 69        | (66, 1), (68, 10), (70, 1)       |
| 18, 20        | (19, 4)                          | 68, 70        | (67, 1), (69, 2), (71, 1)        |
| 19, 21        | (18, 1), (20, 5)                 | 69, 71        | (68, 3), (70, 8), (72, 1)        |
| 20, 22        | (19, 1), (21, 2), (23, 3)        | 70, 72        | (71, 1), (73, 3)                 |
| 21, 23        | (20, 1), (22, 1)                 | 71, 73        | (70, 1), (72, 1), (74, 1)        |
| 22, 24        | (21, 1), (23, 3), (25, 1)        | 72, 74        | (73, 12), (75, 1)                |
| 23, 25        | (22, 1), (24, 1)                 | 73, 75        | (72, 1), (74, 9), (76, 1)        |
| 24, 26        | (23, 2), (25, 5)                 | 74, 76        | (73, 1), (75, 10)                |
| 25, 27        | (24, 1), (26, 4)                 | 75, 77        | (74, 3), (76, 11)                |
| 26, 28        | (27, 4)                          | 76, 78        | (77, 9), (79, 4)                 |
| 27, 29        | (28, 5)                          | 77, 79        | (76, 2), (78, 3), (80, 1)        |
| 28, 30        | (29, 2), (31, 2)                 | 78, 80        | (79, 4)                          |
| 29, 31        | (28, 1), (30, 5)                 | 79, 81        | (78, 1), (80, 2), (82, 1)        |
| 30, 32        | (31, 2), (33, 2)                 | 80, 82        | (79, 1), (81, 6), (83, 1)        |
| 31, 33        | (32, 1)                          | 81, 83        | (80, 2), (82, 8)                 |
| 32, 34        | (31, 1), (33, 4)                 | 82, 84        | (83, 1), 85, 1)                  |
| 33, 35        | (32, 1), (34, 5)                 | 83, 85        | (82, 1)                          |
| 34, 36        | (33, 1), (35, 2)                 | 84, 86        | (85, 13), (87, 3)                |
| 35, 37        | (36, 8)                          | 85, 87        | (84, 2), (86, 7)                 |
| 36, 38        | (37, 1), (39, 1)                 | 86, 88        | (87, 2), (89, 1)                 |
| 37, 39        | (36, 1), (38, 8), (40, 1)        | 87, 89        | (86, 1), (90, 1)                 |
| 38, 40        | (39, 1), (41, 4)                 | 88, 90        | (87, 1), (89, 4), (91, 2)        |
| 39, 41        | (38, 1), (40, 3)                 | 89, 91        | (90, 7)                          |
| 40, 42        | (41, 11), (43, 1)                | 90, 92        | (91, 10), (93, 1)                |
| 41, 43        | (40, 3), (42, 4)                 | 91, 93        | (90, 4), (92, 5)                 |
| 42, 44        | (43, 8)                          | 92, 94        | (91, 1), (93, 6), (95, 2)        |
| 43, 45        | (44, 4), (46, 1)                 | 93, 95        | (92, 2), (94, 11)                |
| 44, 46        | (45, 4), (47, 1)                 | 94, 96        | (95, 2), (97, 1)                 |
| 45, 47        | (46, 4), (48, 1)                 | 95, 97        | (94, 1), (96, 3), (98, 1)        |
| 46, 48        | (47, 1), (49, 2)                 | 96, 98        | (97, 4) (99, 2)                  |
| 47, 49        | (46, 2), (48, 4)                 | 97, 99        | (96, 3), (98, 14)                |
| 48, 50        | (49, 9), (51, 1)                 | 98, 100       | (99, 11), (101, 2)               |
| 49, 51        | (48, 4), (50, 8)                 | 99, 101       | (98, 7), (100, 12)               |

**Total Error Count: 663** 

| Consistant retention-bit errors|
| ------------------------------ |
| Bit-flips for row    1: 1      |
| Bit-flips for row    5: 1      |
| Bit-flips for row    6: 1      |
| Bit-flips for row   11: 1      |
| Bit-flips for row   13: 1      |
| Bit-flips for row   19: 1      |
| Bit-flips for row   23: 2, 3   |
| Bit-flips for row   31: 1      |
| Bit-flips for row   33: 1      |
| Bit-flips for row   40: 1      |
| Bit-flips for row   46: 1      |
| Bit-flips for row   48: 1      |
| Bit-flips for row   67: 1      |
| Bit-flips for row   68: 1      |
| Bit-flips for row   70: 1      |
| Bit-flips for row   72: 1      |
| Bit-flips for row   73: 1      |
| Bit-flips for row   74: 1      |
| Bit-flips for row   76: 1      |
| Bit-flips for row   79: 1      |
| Bit-flips for row   80: 1      |
| Bit-flips for row   82: 1      |
| Bit-flips for row   87: 1      |
| Bit-flips for row   90: 1      |
| Bit-flips for row   91: 1      |
| Bit-flips for row   96: 1      |
| Bit-flips for row   98: 1      |
| Bit-flips for row   99: 1      |

## Rowhammer bits that flipped: Side by Side comparison to Refresh Rate

These are a few of the many bits that flipped from the rowhammer effect.
The rowhammer effect was tested on bank 0 with pairs of rows between row #0 and row #102. The data we tried writing is a single word pattern 0xaaaaaaaa. 
The bit number is the number of bit in the column. There are 1024 columns, each referencing 16 bits in a row, thus the column number is from 0 - 15.
We've tested the nexys4dr board at different refresh rates. The higher the refresh rate the bit error appeared, the less comparable the bit is to the refresh rate.

Attacked rows 0, 2 in bank 0
| Address (BIST) | Address (Rowhammer) | Row | Bank | Column | Bit number (1-64) | Refresh rate appeared (Trefi ranges from 7.8 us to 0.512 sec) |
| -------------- | ------------------- | --- | ---- | ------ | ---------- | --------------------- |
| 0x0000874 | 0x400043a0 | 1 | 0 | 464 | 32 | Not found |
| 0x000087d | 0x400043e8 | 1 | 0 | 500 | 3  | Not found |
| 0x0000880 | 0x40004400 | 1 | 0 | 512 | 45 | 0.032 ms  |
| 0x000088d | 0x40004468 | 1 | 0 | 564 | 33 | 0.512 sec |
| 0x00008d6 | 0x400046b0 | 1 | 0 | 856 | 55 | Not found |


Attacked rows 1, 3 in bank 0
| Address (BIST) | Address (Rowhammer) | Row | Bank | Column | Bit number (1-64) | Refresh rate appeared (Trefi ranges from 7.8 us to 0.512 sec) |
| -------------- | -------------------- | --- | ---- | ------ | ---------- | --------------------- |
| 0x0000020 | 0x40000100 | 0 | 0 | 128  | 25 | Not found |
| 0x000004e | 0x40000270 | 0 | 0 | 312  | 49 | Not found |
| 0x000005f | 0x400002f8 | 0 | 0 | 380  | 42 | 0.512 sec |
| 0x0000063 | 0x40000318 | 0 | 0 | 396  | 50 | 0.256 sec |
| 0x00000a5 | 0x40000528 | 0 | 0 | 660  | 4  | Not found |
| 0x00000af | 0x40000578 | 0 | 0 | 700  | 64 | Not found |
| 0x00000b8 | 0x400005c0 | 0 | 0 | 736  | 42 | Not found |
| 0x00000cd | 0x40000668 | 0 | 0 | 820  | 4  | Not found |
| 0x00000ec | 0x40000760 | 0 | 0 | 944  | 17 | Not found |
| 0x0001001 | 0x40008008 | 2 | 0 | 4    | 44 | 0.256 sec |
| 0x0001012 | 0x40008090 | 2 | 0 | 72   | 48 | 0.256 sec |
| 0x0001018 | 0x400080c0 | 2 | 0 | 96   | 34 | 0.256 sec |
| 0x0001037 | 0x400081b8 | 2 | 0 | 220  | 13 | Not found |
| 0x0001039 | 0x400081c8 | 2 | 0 | 228  | 32 | Not found |
| 0x000103C | 0x400081e0 | 2 | 0 | 240  | 19 | Not found |
| 0x0001040 | 0x40008200 | 2 | 0 | 256  | 1  | Not found |
| 0x0001056 | 0x400082b0 | 2 | 0 | 344  | 3  | Not found |
| 0x0001062 | 0x40008310 | 2 | 0 | 392  | 17 | Not found |
| 0x0001065 | 0x40008328 | 2 | 0 | 404  | 44 | Not found |
| 0x0001075 | 0x400083a8 | 2 | 0 | 468  | 16, 22 | 0.512 sec, Not found |
| 0x0001086 | 0x40008430 | 2 | 0 | 536  | 6  | Not found |
| 0x000109f | 0x400084f8 | 2 | 0 | 636  | 6  | Not found |
| 0x00010a8 | 0x40008540 | 2 | 0 | 672  | 33 | Not found |
| 0x00010ab | 0x40008558 | 2 | 0 | 684  | 49 | 0.032 sec |
| 0x00010b2 | 0x40008590 | 2 | 0 | 712  | 47 | Not found |
| 0x00010be | 0x400085f0 | 2 | 0 | 760  | 42 | 0.256 sec |
| 0x00010cb | 0x40008658 | 2 | 0 | 812  | 24 | Not found |
| 0x00010d8 | 0x400086c0 | 2 | 0 | 864  | 5, 19 | Not found, 0.016 sec |
| 0x00010f3 | 0x40008798 | 2 | 0 | 972  | 58 | 0.512 sec |
| 0x00010fe | 0x400087f0 | 2 | 0 | 1016 | 58 | Not found |

Attacked rows 2, 4, bank 0
| Address (BIST) | Address (Rowhammer) | Row | Bank | Column | Bit number (1-64) | Refresh rate appeared (Trefi ranges from 7.8 us to 0.512 sec) |
| -------------- | -------------------- | --- | ---- | ------ | ---------- | --------------------- |
| 0 | 0x4000c198 | 3 | 0 | 204 | 0 | Not found |
| 0 | 0x4000c208 | 3 | 0 | 260 | 0 | Not found |
| 0 | 0x4000c2c0 | 3 | 0 | 352 | 0 | Not found |
| 0 | 0x4000c310 | 3 | 0 | 392 | 0 | Not found |
| 0 | 0x4000c778 | 3 | 0 | 956 | 0 | Not found |


## Nexys Video board

* Clock Rate: 100 MHz

| Wait Time (sec) | Refresh Rate | Refresh Rate (ck) | Errors Writing Ones (Non-Irradiated board) | Errors Writing Zeros (Non-Irradiated board) | Errors Writing Ones (Irradiated board) | Errors Writing Zeros (Irradiated board) |
| ---- | ---------- | -------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| 10   | 7.82 us    | 782            | 0                   | 0                   | 3                   | 1                   |
| 10   | 15.64 us   | 1564           | 7                   | 0                   | 21                  | 12                  |
| 10   | 31.28 us   | 3128           | 28                  | 23                  | 79                  | 71                  |
| 10   | 62.56 us   | 6256           | 113                 | 140                 | 346                 | 312                 |
| 300  | 125.12 us  | 12512          | 550                 | 481                 | 1080                | 912                 |
| 300  | 250.24 us  | 25024          | 1674                | 1595                | 3211                | 2758                |
| 300  | 500.48 us  | 50048          | 4742                | 4723                | 8237                | 7462                |
| 300  | 1.00 ms    | 100096         | 12699               | 12727               | 22504               | 21085               |
| 300  | 2.00 ms    | 200192         | 34252               | 34759               | 62252               | 59315               |
| 360, 300 | 4.00 ms    | 400384         | 93175               | 95465               | 154272              | 150965              |
| 360, 300 | 8.01 ms    | 800768         | 239633              | 240749              | 321726              | 314821              |
| 360, 300 | 16.02 ms   | 1601536        | 737208              | 753296              | 787502              | 750565              |
| 360, 300 | 32.03 ms   | 3203072        | 2940167             | 2932372             | 2366459             | 2268456             |

## Antmicro Datacenter DRAM Tester

Command used to characterize DRAM:
```
python refresh_plotter.py --tty_port 6 --filename refresh_test_antmicro_non_irradiated_782_1601536 --log_dir refresh_test_antmicro_non_irradiated_mem2_test --beg_refresh_rate 782 --end_refresh_rate 1601536 --error_limit 0
```

* Clock Rate: 100 MHz

| Wait Time (sec) | Refresh Rate | Refresh Rate (ck) | Errors Writing Ones (Non-Irradiated board) | Errors Writing Zeros (Non-Irradiated board) | Errors Writing Ones (Irradiated board) | Errors Writing Zeros (Irradiated board) |
| ---- | ---------- | -------------- | ------------------- | ------------------- | ------------------- | ------------------- |
| 10   | 7.82 us    | 782            | 0                   | 0                   | 85                  | 94                  |
| 10   | 15.64 us   | 1564           | 0                   | 0                   | 388                 | 272                 |
| 10   | 31.28 us   | 3128           | 0                   | 0                   | 1920                | 963                 |
| 10   | 62.56 us   | 6256           | 0                   | 0                   | 7807                | 3528                |
| 300  | 125.12 us  | 12512          | 0                   | 1                   | 29688               | 12681               |
| 300  | 250.24 us  | 25024          | 63                  | 45                  | 95330               | 40613               |
| 300  | 500.48 us  | 50048          | 3398                | 1919                | 316372              | 129721              |
| 300  | 1.00 ms    | 100096         | 96656               | 50383               | 961445              | 393673              |
| 300  | 2.00 ms    | 200192         | 2192508             | 1096765             | 4641320             | 2030603             |
| 300  | 4.00 ms    | 400384         | 30399909            | 14008331            | 37704022            | 17778948            |
| 300  | 8.01 ms    | 800768         | 159688078           | 81328298            | 170678618           | 89000510            |
| 300  | 16.02 ms   | 1601536        | 257454737           | 186911470           | 262641028           | 202393070           |
| 300  | 32.03 ms   | 3203072        | 268105687           | 245450137           | 268355830           | 254212816           |

### Refresh Rates 125.12 us - 32.03 ms (12512-3203072 ck) Non-Irradiated Board
![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/b4fee2b5-d1b4-49be-b536-86a5c4260570)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/47d51c2d-30ff-4823-adad-cb3a0741474a)

### Refresh Rates 7.82 us - 32.03 ms (782-6256 ck) Irradiated Board
![Figure_1](https://github.com/byuccl/ddr_rowhammer/assets/83432874/2c738bdd-6d24-4073-bf22-41d87f9331b2)
![Figure_2](https://github.com/byuccl/ddr_rowhammer/assets/83432874/dbae4bbb-c2d1-4133-9024-39a620ebe46c)
