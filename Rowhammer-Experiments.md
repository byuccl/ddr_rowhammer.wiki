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

**Date: 06/06/2023**
* ```python hw_rowhammer.py --hammer-only 4 6 --read_count 1000```

Returned status OK as there were no errors

* ```python rowhammer.py --al-rows --nrows 50```

Returned status OK as there were no errors 

* ```python hw_rowhammer.py --row-pairs random --start-row 4 --nrows 10```

Returned status OK as there were no errors

* ```python hw_rowhammer.py --pattern 01_in_row --all-rows --nrows 512 --read_count_range 10e4 10e5 20e4```

This command selects all row pairs (from 0 to nrows - 1) and perform a set of tests for different read count values, starting from 10e4 and ending at 10e5 with a step of 20e4. It takes long to run. Still waiting for it to be done to see results

Returned  

**Date: 06/01/2023**

* ```python hw_rowhammer.py --all-rows --nrows 5```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --all-rows --start-row 10 --nrows 16 --row-jump 2 --row-pair-distance 3```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --row-pairs const --const-rows-pair 4 6```

This command basically did not affect the board as it returned status OK since it did not find any errors


# Notes and Issues
The Rowhammer-test gets stuck when running a command with --no-refresh. This is an issue that has been posted on the rowhammer-tester github last week (5/22-26) so wait until the problem is fixed

There are 2 versions of the rowhammer script: 
* rowhammer.py: uses regular memory access via EtherBone to fill/check the memory (slower)
* hw_rowhammer.py: BIST blocks will be used to fill/check the memory (much faster, but with some limitations regarding fill pattern)