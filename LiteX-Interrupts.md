
In brief, when an exception occurs with the VexRiscv, a trap handler is called. The BIOS code sets up one interrupt handler that handles both interrupts and traps. Looking at the default interrupt handler shows that any trap, other than a UART interrupt, goes unprocessed.
litex/litex/litex/soc/software/libbase/isr.c (line 235)

The trap handler (which calls the isr function) is setup in this assembly code:
litex/litex/litex/soc/cores/cpu/vexriscv/crt0.S (line 59)

To figure out what is happening when an exception occurs will require some bios code changes. The interrupt/trap handler would need to be modified to read the CSR.MCAUSE register to determine the reason the trap handler was called. Some of the reasons include:

* instruction fetch error
* data bus fetch error
* load/store misaligned trap
* illegal instruction error

It is possible that the default configuration of the VexRiscv core used by litex may not have the logic to issue the errors without adding a plugin module.
https://github.com/SpinalHDL/VexRiscv#plugins
I enabled interrupts with `irq_setie(1)` and did not get any exceptions displayed using printf's in the trap handler when intentionally causing exceptions. I even used the --cpu-variant=full option during a build. So I suspect that the default configuration of the VexRiscv core does not have the requisite plugin modules. However, other factors that I haven't tracked down may still be preventing traps from occurring, such as an incorrect privilege level, another enable bit that didn't get set somewhere, etc.

More detail about VexRiscv traps can be found here:
https://tomverbeure.github.io/2021/07/18/VexRiscv-OpenOCD-and-Traps.html#vexriscv-traps

--Scott