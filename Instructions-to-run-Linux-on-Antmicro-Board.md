1. After setting up the ECC designs following [Setup ECC Design](https://github.com/byuccl/ddr_rowhammer/wiki/Instructions-to-setup-our-ECC-designs), make sure you run ```make load``` with the board plugged in. 

2. The following files need to be added to the SD-card:
* boot.json
* Image
* opensbi.bin
* rootfs.cpio
* rv32.dtb

They can be found at ./ddr_rowhammer/beam-test/soc/linux-on-litex-vexriscv/images

if any of the files are not there, then go to [Linux-on-litex hub](https://github.com/litex-hub/linux-on-litex-vexriscv/issues/164), download the zip file [linux-on-litex-zip](https://github.com/litex-hub/linux-on-litex-vexriscv/files/8331338/linux_2022_03_23.zip), and get the files from there after extracting it. 

3. Disconnect the SD-card from the computer and connect it on the board
4. Now, to run linux on the board, ```source env.sh``` and then run ```litex_term /dev/ttyUSBx``` x being 1, 2, or 3