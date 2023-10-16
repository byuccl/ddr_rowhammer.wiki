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
