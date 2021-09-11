This page details the technical details of the WSR toolbox components. These will be updated periodically to reflect the most recent toolbox release version.

![Sample-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/system_architecture.png) 

It is comprised of three components:- 1) Input data streams, 2) Computation module (Python wrapper and core C++ library) and 3) Ouput data and metrics. The wrapper provides flexibility by enabling the usage of our toolbox features in python frameworks. The core WSR modules are accessible as a C++ application or a static library. The computation module processes the two input data streams - robot displacements calculated using pose measurements and the signal phase extracted from CSI data to compute AOA profile.

 ## Input data streams
**CSI data:** It is a matrix of dimension [$M$ x $scnum$] where $M$ is the number of WiFi (5 GHz) packets and $scnum$ is the number of signal subcarriers. The Intel 5300 card exposes 30 sub-carriers. To collect CSI data for this card, we use the modified version of the Linux 802.11n CSI toolbox. Details about the driver installation and required hardware are available in our [wiki](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Intel-5300-WiFi-card). Details on parsing CSI data can be found in the [readCsiData](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L49-L172) function in the source code.

**Robot displacement:** The toolbox uses the estimated pose of a robot in its local reference frame to calculate displacement. Any local inertial sensor can be used as long as the input is provided in the following format (minimum requirement):
```
{sec,nsec,x,y,z,qx,qy,qz,qw}
``` 
where sec and nsec refer the local timestamp in seconds and nanoseconds respectively; {x,y,z} are the estimated position coordinates form the sensor. The toolbox currently uses a csv file to read the estimated pose. Our experiments use the pose estimates form the Intel T265 tracking camera (we use the ROS package to store the pose data in a csv file using our robot ROS control code. The toolbox running independently of the control code then uses the csv file as input). To modify the behavior of the parsing, refer the function [formatTrajectory_v2](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L655-L778) in the source code.  

## Computation Module
This module consists of the python wrapper and core library. The wrapper provides bindings to the core library so that the toolbox functionalities can be accessible to any python based framework. The core library is a C++ framework comprising of four submodules as described below. The main C++ function in the source code is [calculate_AOA_profile](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Module.cpp#L148-L362).

### Initialization and Precomputation Module
Initializes parameters based on input configuration file for easy switching between a multitude of processing options and precomputes a part of calculations for faster realtime computation. A complete description of the config file parameter can be found in our [wiki](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Configuration-File-parameters).

### CSI Processor
Handles the processing CSI data to extract signal phase. To calculate AOA for each transmitting robot, this module filters CSI data unique to a pair of receiving and transmitting robots and then uses the *Channel reciprocity* to cancel out *Carrier Frequency Offset* (CFO). Details to perform this are in the function [getForwardReverseChannelcounter](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L445-L520) in the source code.

### Displacement Processor
Calculates robot displacement from a subset of poses corresponding to the WiFi signal measurements to emulate a virtual antenna array. Given the difference in data streaming frequency of WiFi packets (minimum 100 Hz) and pose estimation, not all the positions of the receiving robot correspond to a WiFi channel measurement. Hence, the module interpolates these missing positions (indicated by bold orange line in architecture diagram) to ensures that for each channel measurement, there exists a corresponding position measurement. The functions that enable this are [returnClosestIndices](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L788-L831) and [interpolate](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L839-L900).

### AOA profile computation
This module uses the processed channel measurements and displacement from interpolated positions to compute AOA profile using the Bartlett estimator. The core function for the algorithm is [compute_profile_bartlett_multithrea](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Module.cpp#L420-L635) 

## Functionalities
\noindent \textbf{Channel measurement with minimal inter-robot communication.} The WSR toolbox uses phase information that can be retrieved from CSI data. To enable this capability, we also release the modified version of Intel 5300 card WiFi driver, that was first released with Linux 802.11n CSI Tool~\cite{Halperin_csitool}. The MAC ID of a robot is encoded in header of WiFi packets broadcasted from it to enable unique identification. The driver modification also allows robot $j$ to immediately auto-transmit packets when it detects a broadcasted packet from robot $i$. We note that every robot in the team needs to install the modified WiFi driver on their on-board computers to facilitate collection of CSI data. 

\noindent \textbf{Estimating channel phase using minimal processing.} Computing ${F_{ij}(\phi,\theta)}$ requires accurate CSI data. However, this data is comprised of multiple subcarriers (30 are accessible on Intel 5300 card) each varying slightly in phase form the other \cite{Tse2005FundamentalsOW}. A full usage of this information would require computing and combining ${F_{ij}(\phi,\theta)}$ for each subcarrier leading to high processing overhead. Hence, we interpolate the phase across the subcarriers to reduce the utilization of multi-dimensional phase to a scalar value corresponding to the true center frequency. This also increase phase accuracy by averaging out any errors in individual subcarrier phase measurements.

## Deployment considerations
The toolbox running on a receiving robot (or off-board) requires the CSI data for both the transmitting and receiving robot. Current setup requires

## Features coming soon!


