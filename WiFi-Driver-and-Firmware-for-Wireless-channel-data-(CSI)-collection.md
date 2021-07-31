This is a modified version of the supplementary code released as part [Linux 802.11n CSI Tool](http://dhalperi.github.io/linux-80211n-csitool/) 

## Hardware Requirements
The driver requires Ubuntu 16.04 and SBC which has a mpcie slot to connect the Intel 5300 WiFi card. Currently tested on the following platforms -

- [x] UP Squared Board (OS installation steps [here](https://github.com/up-board/up-community/wiki/Ubuntu_16.04)). Check Specs [here](https://up-shop.org/up-squared-series.html)
- [x] Intel Apollo Lake N4200 (Same OS installation steps as above). Check specs [here](https://www.onlogic.com/epm163/)

## Hardware connection
![Sample-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/sample-hardware-setup.png)

## Modified Driver and Firmware Setup Steps

1. Prerequisites

Connect to the board directly (using keyboard/mouse) and make sure that it is plugged in to internet via an ethernet cable.

Reference : [Linux 802.11n CSI Tool installation instructions](http://dhalperi.github.io/linux-80211n-csitool/installation.html)

Clone this repository in home directory and update script permissions
```
git clone https://github.com/Harvard-REACT/WSR-WifiDriver
chmod +x WSR-WifiDriver/env_setup_1.sh WSR-WifiDriver/env_setup_2.sh
```

2. Run the first environement setup script
```
./WSR-WifiDriver/env_setup_1.sh 
```

3. MAC address setup to enable robot packet identification
Change the MAC address in the iwlwifi/dvm/rx.c on line 44 which is the special_packet variable. (use any text editor)

Change the sub-string 17-22 from 0xff to intended MAC address as source MAC address.
```
vim ~/WSR-WifiDriver/iwlwifi/dvm/rx.c
```

e.g Setting the value to
```
0x00, 0x21, 0x6a, 0x39, 0x83, 0xa0
``` 
enables the TX_Neighbor robot to embed a MAC ID 00:21:6A:39:83:A0 in the packets automatically transmitted. 

Note: Please make the above changes in all robots on which the driver is installed. 

4. Compile the drivers
```
cd ~
cpuCores=`cat /proc/cpuinfo | grep "cpu cores" | uniq | awk '{print $NF}'`
sudo make -j $cpuCores -C /lib/modules/$(uname -r)/build M=~/WSR-WifiDriver/iwlwifi/ modules
```

5. Clone the modified linux-80211n-csitool-supplementary
```
git clone https://github.com/Harvard-REACT/WSR-Toolbox-linux-80211n-csitool-supplementary.git
```

6. Run the second environement setup script
```
./WSR-WifiDriver/env_setup_2.sh
```

7. Build userspace csi data logging tool as per step 4 in [Linux 802.11n CSI Tool installation instructions](http://dhalperi.github.io/linux-80211n-csitool/installation.html) to install the modified firmware
```
cd ~
make -C WSR-Toolbox-linux-80211n-csitool-supplementary/netlink
```

## Verify drivers are working

Load the dirvers and pass the required channel and bandwidth as parameters by running the setup script
```
cd ~
chmod +x ~/WSR-WifiDriver/setup.sh
sudo ./WSR-WifiDriver/setup.sh <channel> <bandwidth>
```
e.g
```
sudo ./WSR-WifiDriver/setup.sh 108 HT20
```
To verify that the network interface has been set to monitor mode, the following should be the output when running iwconfig

```
iwconfig

```

Expected output

```
mon0      IEEE 802.11  Mode:Monitor  Frequency:5.54 GHz  Tx-Power=15 dBm   
          Retry short limit:7   RTS thr:off   Fragment thr:off
          Power Management:off
          

wlp1s0    IEEE 802.11  Mode:Monitor  Frequency:5.54 GHz  Tx-Power=15 dBm   
          Retry short limit:7   RTS thr:off   Fragment thr:off
          Power Management:off

```

## Setup of packet injection (Reference [Packet Injection](https://github.com/dhalperi/linux-80211n-csitool-supplementary/tree/master/injection))

1. compile LORCONv1
```
cd lorcon-old
make -j $cpuCores
sudo make install
```

3. Change the source MAC address in random_packet (during packet injection) to the robot's MAC address.

```
vim ~/WSR-Toolbox-linux-80211n-csitool-supplementary/linux-80211n-csitool-supplementary/injection/random_packets.c
```

In file random_packet.c, modify the MAC addres on line 103 with corresponding address that was used in rx.c (Step 3 in 'Modified Driver and Firmware Setup').

4. Compile the packets injection code (make sure that Step 6 of previous section is completed
```
cd ~
make -C WSR-Toolbox-linux-80211n-csitool-supplementary/injection
```

## Collecting CSI data packets
### On the Transmitting robot start packet transmission

1. Load the network interface and set to monitor mode, using a channel (else the following [issue](https://github.com/dhalperi/linux-80211n-csitool-supplementary/issues/132) will be seen
```
cd ~
sudo ./WSR-WifiDriver/setup.sh 108 HT20
```

2. Start packet transmission
```
sudo ./WSR-Toolbox-linux-80211n-csitool-supplementary/injection/random_packets <total_packets to send> <packet_size> 1 <frequency>
```

e.g. To send 10000 packets, each of size 29 with 1000 packets sent every 100 ms

```
sudo ./linux-80211n-csitool-supplementary/injection/random_packets 100000 29 1 1000
```

### On receiving robot
1. Load the network interface (using the same channel) and set to monitor mode
```
cd ~
sudo ./WSR-WifiDriver/setup.sh 108 HT20
```

2. To log CSI data to a file
```
sudo ~/WSR-Toolbox-linux-80211n-csitool-supplementary/netlink/log_to_file csi.dat
```





