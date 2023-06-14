The purpose of this page is to document in detail all the row hammer experiments that are performed.
The intent of this document is to be like a "lab book" where all experiments are recorded (included failures or those that don't produce any useful results).
This should be verbose and include detailed examples.

In order to run such experiments, follow [Instructions to setup rowhammer-tester](https://github.com/byuccl/ddr_rowhammer/wiki/Instructions-to-Setup-the-rowhammer-tester) 

# Experiments

In this section, provide 

## Antmicro Board

Sample experiment:

**Date: 06/01/23**

* ```python hw_rowhammer.py --all-rows --nrows 5```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --all-rows --start-row 10 --nrows 16 --row-jump 2 --row-pair-distance 3```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --nrows 512 --read_count 10e6 --pattern 01_in_row --row-pairs const --const-rows-pair 54 133 --no-refresh```

This command kept breaking because the no-refresh command is broken. It gets stuck and does not work. 
## Arty A7

Sample experiment:

**Date: 06/14/2023**
* ```python rowhammer.py --nrows 512 --read_count 10e6 --pattern 01_in_row --row-pairs const --const-rows-pair 12 15 --bank 2```

Returned status OK as there were no errors 

* ``` python rowhammer.py --nrow 512 --read_count 10e7 --pattern 01_in_row --row-pairs const --const-rows-pair 21 23 --bank 3 ```

Returned status OK as there were no errors 

* ``` python rowhammer.py --nrow 1024 --read_count 10e8 --pattern 01_in_row --row-pairs const --const-rows-pair 27 29 --bank 4 ```

Returned status OK as there were no errors 

* ``` python hw_rowhammer.py --nrow 1024 --read_count 10e9 --pattern 01_in_row --row-pairs const --const-rows-pair 27 29 --bank 4 ```

Returned status OK as there were no errors 

* ``` python hw_rowhammer.py --pattern 01_in_row --all-rows --start-row 3 --nrows 60 --row-jump 5 --read_count 10e4```

Returned status OK as there were no errors

* ``` python rowhammer.py --pattern 01_in_row --all-rows --start-row 2 --nrows 80 --row-jump 3 --read_count 10e6 --bank 4```

Returned status OK as there were no errors
***

**Date: 06/09/2023**
* ```python hw_rowhammer.py --row-pairs random --start-row 10 --nrows 20```

Returned status OK as there were no errors

* ```python hw_rowhammer.py --row-pairs sequential --start-row 4 --nrows 10```

Returned status OK as there were no errors 

* ```python hw_rowhammer.py --row-pairs random --start-row 30 --nrows 50```

Returned status OK as there were no errors

* ```python hw_rowhammer.py --row-pairs sequential --start-row 15 --nrows 25```

Returned status OK as there were no errors 

* ```python hw_rowhammer.py --row-pairs const --const-rows-pair 10 12```

Returned status OK as there were no errors 

* ```python hw_rowhammer.py --pattern 01_in_row --all-rows --nrows 256 --read_count_range 10e4 10e6 20e4```

This command selects all row pairs (from 0 to nrows - 1) and perform a set of tests for different read count values, starting from 10e4 and ending at 10e6 with a step of 20e4. It returned OK as there were no errors found. 

***

**Date: 06/08/2023**

* ```python playbook.py configs/example_row_list_minimal.json ```

Using generated target files in: ../../../build/arty

Progress: [========================================] 65536 / 65536 

Row sequence: 

[0, 2, 4, 6, 14, 12, 10, 8, 16, 18]

Generating payload:

  tRAS = 5

  tRP = 3

  tREFI = 782

  tRFC = 16

  Repeatable unit: 190

  Repetitions: 19

  Payload size =  0.10KB / 32.00KB

  Payload per-row toggle count = 0.010K  x10 rows

  Payload refreshes (if enabled) = 10 (disabled)

  Expected execution time = 1743 cycles = 0.017 ms

Transferring the payload ...

Executing ... 

Total elapsed time: 42.475 ms

Progress: [========================================] 65536 / 65536 (Errors: 0) 


* ```python playbook.py configs/example_hammer_minimal.json ```

Using generated target files in: ../../../build/arty

Progress: [========================================] 3072 / 3072 

Rows: [0, 2]

Generating payload:

  tRAS = 5

  tRP = 3

  tREFI = 782

  tRFC = 16

  Repeatable unit: 190

  Repetitions: 95

  Payload size =  0.04KB / 32.00KB

  Payload per-row toggle count = 0.010K  x2 rows

  Payload refreshes (if enabled) = 10 (disabled)

  Expected execution time = 1103 cycles = 0.011 ms

Transferring the payload ...

Executing ...

Total elapsed time: 42.383 ms

Progress: [========================================] 1024 / 1024 (Errors: 0) 
***

**Date: 06/06/2023**
* ```python hw_rowhammer.py --hammer-only 4 6 --read_count 1000```

Returned status OK as there were no errors

* ```python rowhammer.py --al-rows --nrows 50```

Returned status OK as there were no errors 

* ```python hw_rowhammer.py --row-pairs random --start-row 4 --nrows 10```

Returned status OK as there were no errors

* ```python hw_rowhammer.py --pattern 01_in_row --all-rows --nrows 512 --read_count_range 10e4 10e5 20e4```

This command selects all row pairs (from 0 to nrows - 1) and perform a set of tests for different read count values, starting from 10e4 and ending at 10e5 with a step of 20e4. It returned OK as there were no errors found. 

***

**Date: 06/01/2023**

* ```python hw_rowhammer.py --all-rows --nrows 5```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --all-rows --start-row 10 --nrows 16 --row-jump 2 --row-pair-distance 3```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --row-pairs const --const-rows-pair 4 6```

This command basically did not affect the board as it returned status OK since it did not find any errors

***


# Notes and Issues
The Rowhammer-test gets stuck when running a command with --no-refresh. This is an issue that has been posted on the rowhammer-tester github last week (5/22-26) so wait until the problem is fixed

There are 2 versions of the rowhammer script: 
* rowhammer.py: uses regular memory access via EtherBone to fill/check the memory (slower)
* hw_rowhammer.py: BIST blocks will be used to fill/check the memory (much faster, but with some limitations regarding fill pattern)

There is a directory titled playbook in the rowhammer_tester that contains some configurations for rowhammer tests, you can learn how to write such configurations and try new ones. More information on that found at: [Rowhammer playbook](https://rowhammer-tester.readthedocs.io/en/latest/playbook.html#payload)