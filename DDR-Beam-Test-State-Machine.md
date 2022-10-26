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
This state creates an SSHClient object that connects to the JCM. 
A login attempt is repeated if a timeout or exception occurs.
Transitions:
* Goes immediately to sending a configuration command to the board.

## Configure FPGA
This state takes the newly created SSHClient and sends a command to configure the fpga board with the bitstream.
Transitions:
* If configuration command fails, transition back to see if board is plugged in.
* Else, continue opening Litex via file descriptor /dev/ttyUSB_.

## Connect To Litex
This state opens or "spawns" the Litex application to be controlled automatically. 
It uses a Serial object to open the specified port and connects via the fdspawn object.
Transitions:
* If an exception occurs, go back to configure bitstream on the board.
* Else continue to expect a 'litex>>' prompt.

## Expect Litex Prompt
After opening the port, send a newline character and expect a 'litex>>' output.
Transitions:
* If a timeout or exception occurs while waiting for 'litex>>' prompt, go repower the board.
* Else continue to inject a first fault with the JCM. 

## Repower
An attempt has been made to configure the board and start litex before reaching this state, and this attempt failed.
This state controls the netbooter via telnetlib by turning off and on the outlet connecting to the nexys video board.
Transitions:
* Go immediately to the initialize state, see if the board is plugged in.

## Inject First Fault
After Litex has successfully started, inject a fault into the nexys video board using the SSHClient connected to the JCM earlier.
Transitions:
* Go immediately to sending the bist command.

## Send Bist Command
Start the bist. Litex should be running by this point.
Transitions:
* Go immediately to expecting a title or line of data.

## Expect Title or Data
During bist execution, data will print out every second. This state will save the number of errors from the line to be used for later, and do nothing when a title prints out. A route to reopen Litex will occur if a timeout occurs, otherwise the error counts will be sent to the next state which checks if errors exist.
Transitions:
* If an EOF exception, Timeout exception, or 20 times UnicodeDecodeException occurs, or if invalid input is printed out between a title output, go to correct the fault before reopening Litex.
* Else if the title is received, return to this state.
* Else if data is received, save data in variables and move on to check if errors exist.

## Check if errors exist
Simply see if the variables keeping track of the error counts are nonzero. 
Transitions:
* If errors are detected, move on to check if they are incrementing or not.
* Else, move on to check if a fault injection should occur.

## Check if fault inject
About every two seconds (cycles of data), a fault will be corrected and another will be injected. This state looks at a timer and decides which action should occur. 
Transitions:
* If a fault should not occur, move back to expecting a title or data line to output.
* Else, move on to correct fault and inject fault.

## Correct fault and inject fault
This state simply takes the SSHClient connected to the JCM and sends two commands, one to correct the previous fault and another to inject it.
Transitions:
* Go immediately to expecting a title or data line to output.

## Check if errors increment state
The only transition to this state is one in which error counts are positive. This state saves three old values of errors and compares them to the new ones, and saves two timers that keep track of the number of cycles in which errors increment and the number of cycles where errors do not.
Transitions:
* If errors have been incrementing for a max of 30 cycles, move on to close the bist and correct fault before choosing a course of action to attempt to stop the errors.
* Else if errors have not been incrementing for a max of 10 cycles, move on to simply closing and restarting the bist.

## Close Restart Bist
Only enter this state if errors have been detected and they are no longer incrementing for a set amount of cycles. This state simply restarts the bist and resets the data-provided error counts.
Transitions:
* If a timeout occurs (as the bist closes, a litex>> prompt is expected), go to correct the fault before restarting litex.
* Else go immediately to expecting a title or line of data to output.

## Close Bist Correct Fault
At this point, errors exist and have been incrementing for the last 30 cycles. We will close the bist and correct the fault before moving on to choosing a method of stopping errors from occuring.
Transitions:
* If a timeout occurs, once again because a litex>> prompt is expected to output, go to correct the fault before restarting litex.
* Else move on to attempt to fix the errors from outputting.

## Fix Errors
The bist is closed, the fault is corrected, and one of six options will happen in this order within this state. After only one of these events occurs, a transition to expect a title or data line will occur. First, the bist will simply restart. Next, a command will be sent to litex to scrub the mode registers. Next, a command will be sent to litex to scrub the delay registers. Next, a sdram callibrate command will be sent to litex. Next, an sdram initialize command will be sent to litex. Next, a reboot command will be issued. Finally, a transition will occur to restart litex where, if an error occurs, a reconfiguration command will occur.


