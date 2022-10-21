This page describes the state machine for the Pexpect script running the test.

# States

## Start
This is the initial state that the script runs.
It doesn't do anything.
Transitions:
* Goes immediately to the **Initialize** state

## Initialize
Checks to see if the board is plugged in (TTY USB connection exists).
Has a "USB connection" counter to count the number of TTY connection failures.
Transitions:
* If board is not connected, increment disconnection count and transition back to **Initialize**
  * If five sequential disconnections occur, transition to **TTY Connection Failure**
* If the board connection is successful, go to **JCM Login** state

## TTY Connection Failure
This state is a terminating state that occurs when you cannot connect over TTY. 
There is probably a hardware or physical connection issue if we get to this state.
The script cannot do anything at this point and a physical check needs to be made.

## JCM Login



