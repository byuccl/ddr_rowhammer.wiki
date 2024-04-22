

**Check the instructions under the BYUCCL rowhammer-tester fork:**  [BYUCCL Rowhammer Tester](https://github.com/byuccl/rowhammer-tester/wiki). 
The instructions here are for an older commit but should still be good. 




The following steps are instructions on how to setup the rowhammer-tester: 

1. To install the dependencies needed, run the following command:

```apt install git build-essential autoconf cmake flex bison libftdi-dev libjson-c-dev libevent-dev libtinfo-dev uml-utilities python3 python3-venv python3-wheel protobuf-compiler libcairo2 libftdi1-2 libftdi1-dev libhidapi-hidraw0 libhidapi-dev libudev-dev pkg-config tree zlib1g-dev zip unzip help2man```

If you have Ubuntu 22.04 LTS, run the following command after running the first one: 
	```apt install libtool libusb-1.0-0-dev pkg-config```

2. Clone the rowhammer-tester directory ``` git clone --recursive https://github.com/antmicro/rowhammer-tester.git ``` 

3. After cloning the directory, run the command ```make deps ``` in the rowhammer-tester directory

To build the local documentation, run the following commands: 

	source venv/bin/activate

	pip install -r requirements.txt
	
        python -m sphinx -b html doc build/documentation/html

To check that everything is fine, run ```make test```

If everything is fine, then move to the following steps:

4. In the rowhammer-tester directory run the following commands: 

	```export TARGET=arty ```

	```make build```

If the board used is the antmicro board, use ddr4_datacenter_test_board instead of arty 

5. After the build is done, upload the bit stream to the board by running the command 
	```make upload```

6. After connecting the board to the computer with the ethernet connection, follow the instructions in this page: 
[Network Notes](https://github.com/byuccl/ddr_rowhammer/tree/main/beam-test/network_notes)

7. To get the server running, in the rowhammer-tester directory run the commands:

	```source venv/bin/activate```

	```make srv ```

if there is a problem making the server, try the following command: 

       sudo ip addr add 192.168.100.2/24 dev fpga0

       make srv

8. In a new terminal, open the rowhammer-tester directory and follow the following commands to make sure everything is working fine:

	```source venv/bin/activate```

	```export TARGET=arty```

	```cd rowhammer-tester/scripts/```

        python leds.py
If everything is fine, then on the board itself, there will be one led on going between all leds.

9. To start using the rowhammer-tester now, follow the instructions in [rowhammer-tester](https://rowhammer-tester.readthedocs.io/en/latest/usage.html)

After using the rowhammer-tester, please start adding the experiments tried on: [Rowhammer-experiments](https://github.com/byuccl/ddr_rowhammer/wiki/Rowhammer-Experiments)
	

