The purpose of this page is to document in detail all the row hammer experiments that are performed.
The intent of this document is to be like a "lab book" where all experiments are recorded (included failures or those that don't produce any useful results).
This should be verbose and include detailed examples.

# Experiments

In this section, provide 

# Antmicro Board

Sample experiment:

Date: 06/01/23

* ```python hw_rowhammer.py --all-rows --nrows 5```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --all-rows --start-row 10 --nrows 16 --row-jump 2 --row-pair-distance 3```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --nrows 512 --read_count 10e6 --pattern 01_in_row --row-pairs const --const-rows-pair 54 133 --no-refresh```

This command kept breaking because of the no-refresh command that is broken
# Arty A7

Sample experiment:

Date: 06/01/23

* ```python hw_rowhammer.py --all-rows --nrows 5```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --all-rows --start-row 10 --nrows 16 --row-jump 2 --row-pair-distance 3```

This command basically did not affect the board as it returned status OK since it did not find any errors

* ```python hw_rowhammer.py --row-pairs const --const-rows-pair 4 6```

This command basically did not affect the board as it returned status OK since it did not find any errors


# Notes and Issues
The Rowhammer-test gets stuck when running a command with --no-refresh. This is an issue that has been posted on the rowhammer-tester github last week (5/22-26) so wait until the problem is fixed