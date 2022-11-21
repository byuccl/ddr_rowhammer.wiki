# DDR-Testing-Example

<div examplecodes width="50%">
<table>
<tr>
<th width="50%">
LiteX Terminal
</th>
<th width="50%">
UARTbone
</th>
</tr>
<tr VALIGN=TOP>
<td>

```plaintext
tommycox@EE11238-CCL22:~$ cd ddr-temp/beam-test/soc/
tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ . env.sh 
(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ litex_term /dev/serial/by-id/usb-
usb-Digilent_Digilent_USB_Device_210276689667-if00-port0
usb-FTDI_FT232R_USB_UART_A6003ZG7-if00-port0
(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ litex_term /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A6003ZG7-if00-port0 
 
litex> help

LiteX BIOS, available commands:

leds                     - Set Leds value
flush_l2_cache           - Flush L2 cache
flush_cpu_dcache         - Flush CPU data cache
crc                      - Compute CRC32 of a part of the address space
ident                    - Identifier of the system
help                     - Print this help

serialboot               - Boot from Serial (SFL)
reboot                   - Reboot
boot                     - Boot from Memory

mem_cmp                  - Compare memory content
mem_speed                - Test memory speed
mem_test                 - Test memory access
mem_inject_err           - Inject errors in address space
mem_copy                 - Copy address space
mem_check                - Check address space
mem_write                - Write address space
mem_read                 - Read address space
mem_list                 - List available memory regions

sdram_mr_scrub           - Reset SDRAM Mode Register to defaults.
sdram_mr_write           - Write SDRAM Mode Register
sdram_force_wrphase      - Force write phase
sdram_force_rdphase      - Force read phase
sdram_bist               - Run SDRAM Build-In Self-Test
sdram_bist_chk           - Run SDRAM Build-In Self-Test Checker
sdram_bist_gen           - Run SDRAM Build-In Self-Test Generator
sdram_bist_pat           - Set SDRAM Build-In Self-Test Pattern
sdram_test               - Test SDRAM
sdram_delay_set          - Set SDRAM delay.
sdram_delay_scrub        - Set SDRAM delay to last known good configuration.
sdram_bitslip_set        - Set SDRAM bitslip.
sdram_bitslip_scrub      - Set SDRAM bitslip to last known good configuration.
sdram_cal                - Calibrate SDRAM
sdram_init               - Initialize SDRAM (Init + Calibration)


litex> sdram_bist_pat 0x5a

litex> sdram_bist_gen 0x0 0x20000000 0

litex> sdram_bist_chk 0x0 0x20000000 0
ERRORS (BIST): 0

litex> # Doing uartbone injection here.
Command not found
litex> flush_l2_cache

litex> sdram_bist_chk 0x0 0x20000000 0 
ERRORS (BIST): 1
error addr: 0x40000000, content: 0x12345678, expected: 0x5a5a5a5a
ERRORS (CPU): 1

litex> sdram_bist_pat 0xa5      

litex> sdram_bist_chk 0x0 0x20000000 0
ERRORS (BIST): 33554432
error addr: 0x40000000, content: 0x12345678, expected: 0xa5a5a5a5
error addr: 0x40000004, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000008, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000000c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000010, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000014, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000018, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000001c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000020, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000024, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000028, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000002c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000030, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000034, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000038, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000003c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000040, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000044, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000048, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000004c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000050, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000054, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000058, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000005c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000060, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000064, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000068, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000006c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000070, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000074, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000078, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000007c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000080, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000084, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000088, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000008c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000090, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000094, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000098, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000009c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000a0, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000a4, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000a8, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000ac, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000b0, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000b4, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000b8, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000bc, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000c0, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000c4, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000c8, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000cc, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000d0, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000d4, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000d8, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000dc, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000e0, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000e4, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000e8, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000ec, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000f0, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000f4, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000f8, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x400000fc, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000100, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000104, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000108, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000010c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000110, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000114, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000118, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000011c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000120, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000124, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000128, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000012c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000130, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000134, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000138, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000013c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000140, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000144, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000148, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000014c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000150, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000154, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000158, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000015c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000160, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000164, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000168, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000016c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000170, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000174, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000178, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000017c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000180, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000184, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x40000188, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
error addr: 0x4000018c, content: 0x5a5a5a5a, expected: 0xa5a5a5a5
ERRORS (CPU): 134217728

litex> 
litex> (.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ 
```

</td>
<td>

```plaintext
tommycox@EE11238-CCL22:~$ cd ddr-temp/beam-test/soc/
tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ . env.sh 
(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ litex_server --uart --uart-port /dev/serial/by-id/usb-Digilent_Digilent_USB_Device_210276689667-if00-port0 &
[1] 706728
(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ [CommUART] port: /dev/serial/by-id/usb-Digilent_Digilent_USB_Device_210276689667-if00-port0 / baudrate: 115200 / tcp port: 1234

(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ litex_cli --ident
Connected with 127.0.0.1:47894
LiteX SoC on Nexys Video 2022-11-21 12:34:44
Disconnect
(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ python
Python 3.10.6 (main, Nov  2 2022, 18:53:38) [GCC 11.3.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from litex import RemoteClient
>>> wb = RemoteClient()
>>> wb.open()
Connected with 127.0.0.1:59380
>>> mem_base = 0x40000000
>>> wb.write(mem_base, 0x12345678)
>>> wb.close()
Disconnect
>>> exit()
(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ fg
litex_server --uart --uart-port /dev/serial/by-id/usb-Digilent_Digilent_USB_Device_210276689667-if00-port0
^C(.pyenv) tommycox@EE11238-CCL22:~/ddr-temp/beam-test/soc$ 

```

</td>
</tr>
</table>
</div>