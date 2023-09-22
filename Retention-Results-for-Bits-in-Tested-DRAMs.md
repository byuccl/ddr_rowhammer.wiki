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

* There are regions of addresses in the DRAM that are notably resistant to losing zeros and ones and regions which were not (one bit flip every 4096 addresses vs a few bit flips every other address). To test for these regions, the DRAM was written entirely with ones with a refresh rate of 512 ms. After two hours of waiting, the refresh rate was reset to 7.8us and a read command was sent, and all the errors seen by the BIST were printed out. The following are the general regions of addresses non-resistant to losing bits (a few bit flips every other address). 

| Regions of Addresses Non-Resistant to Losing Ones | Regions of Addresses Resistant to Losing Ones      |
| ------------------------------------------------- | -------------------------------------------------- |
| 0x158000 - 0x2a7fff                               | 0x000000 - 0x157fff                                     |
| 0x400000 - 0x557fff                               | 0x2a8000 - 0x3fffff                                |
| 0x958000 - 0xaa7fff                               | 0x558000 - 0x957fff                                |
| 0xc00000 - 0xd57fff                               | 0xaa8000 - 0xbfffff                                |
| 0xea8000 - 0xffffff                               | 0xd58000 - 0xea7fff                                |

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
