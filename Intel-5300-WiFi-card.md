The WiFi driver and supplementary tool repositories are a modified version of code released as part [Linux 802.11n CSI Tool](http://dhalperi.github.io/linux-80211n-csitool/). Modifications include embedding the MAC ID of a robot in the header of WiFi packets broadcasted from it to enable unique identification and a frame-id in packets to match them for cancelling [CFO](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#carrier-frequency-offset-cfo). The driver modification also allows robot to immediately auto-transmit packets when it detects a broadcasted packet from robot any other robot. Additional details can be found on the [System Architecture Wiki page](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/System-Architecture).

## Modified Driver and Firmware Setup Steps
All the instructions are available in the [WSR-WiFiDriver](https://github.com/Harvard-REACT/WSR-WifiDriver) readme.

## Hardware Requirements
The driver requires Ubuntu 16.04 and SBC which has a mpcie or M2 slot to connect the Intel 5300 WiFi card. Currently tested on the following platforms:
- [x] UP Squared Board (OS installation steps [here](https://github.com/up-board/up-community/wiki/Ubuntu_16.04)). Check Specs [here](https://up-shop.org/up-squared-series.html)
- [x] Intel NUC8i3CYSN (Same OS installation steps as above). Check specs [here](https://ark.intel.com/content/www/us/en/ark/products/128503/intel-nuc-8-home-a-mini-pc-with-windows-10-nuc8i3cysn.html)
- [x] Intel Apollo Lake N4200 (Same OS installation steps as above). Check specs [here](https://www.onlogic.com/epm163/)

## Hardware connection example 
### This shows hardware connection using mpcie slot applicable to UP Squared Board and Apollo Lake N4200 board.
![Sample-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/sample-hardware-setup.png)


### This shows hardware connection using the m2 slot applicable to UP Squared board and Intel NUC. It requires using a [M2 to mpcie connector](https://www.amazon.com/NGFF-Adapter-Cable-Combo-Bluetooth/dp/B07ZKNQK3G/ref=sr_1_3?keywords=M.2+%28NGFF%29+Key+B%2FM%2FB%2BM+to+Mini+PCI-E+Adapter+with+FFC+Cable&qid=1637167795&sr=8-3)
![M2-NUC-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/NUC_setup.PNG)

**Note**: 
1. Use the shortest FPC cable for the connector since using a longer one can potentially lead to hardware delays causing incorrect [CFO](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#carrier-frequency-offset-cfo) cancellation.
2. For Intel NUC, disable auto connection for the inbuild WiFi card interface (e.g., wlo1) as it interferes with the 5300 card during to usage of same driver. It can be disabled by making the following entry :
```
echo iface wlo1 inet manual | sudo tee -a /etc/network/interfaces
``` 
3. For Intel NUC, disable Secure Boot from the BIOS; without this step, the modified WiFi driver will not be updated in the kernel.

## Data packet structure
The structure to store information extracted from the WiFi packets and their corresponding CSI data is as follows:
```
struct DataPacket{
    unsigned long timestamp_low;
    unsigned short bfee_count;
    unsigned int Nrx;
    unsigned int Ntx;
    unsigned int rssi_a; // Signal strength at antenna 1
    unsigned int rssi_b; // Signal strength at antenna 2
    unsigned int rssi_c; // Signal strength at antenna 3
    char noise;
    unsigned int agc;
    unsigned int fake_rate_n_flags;
    unsigned long tv_sec;  //  Default: Broadcasted packet local timestamp (seconds)
    unsigned long tv_usec; //  Default: Broadcasted packet local timestamp (micro seconds)
    unsigned long frame_count; // New : Broadcasted packet ID
    double ts; // New : Broadcasted packet ID
    std::string mac_real;
    std::complex<double> csi[30][3];
    double perm[3];
};
```
Some of the fields in the above structure are directly extracted from the data packet information logged in the csi.dat files obtained using [log_to_file](https://github.com/Harvard-REACT/WSR-WifiDriver#on-receiving-robot), while others are calculated in the function [read_bfee_timestamp_mac](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L178-L260) when parsing. This function is a modified version of the one available in [Linux 802.11n CSI Tool](http://dhalperi.github.io/linux-80211n-csitool/).

## Broadcasted Packet structure
Note: Check random_packets.






