This page details the technical details of the WSR toolbox components. These will be updated periodically to reflect the most recent toolbox release version. Users are recommended to first refer the 'System Architecture' section of our paper [**Toolbox  Release:  A  WiFi-Based  Relative  Bearing  Sensor  for  Robotics**](https://arxiv.org/abs/2109.12205) for an overview.  

![Sample-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/system_architecture.png) 

It is comprised of three components:- 1) Input data streams, 2) Computation module (Python wrapper and core C++ library) and 3) Ouput data and metrics. The wrapper provides flexibility by enabling the usage of our toolbox features in python frameworks. The core WSR modules are accessible as a C++ application or a static library. The computation module processes the two input data streams - robot displacements calculated using pose measurements and the signal phase extracted from CSI data to compute AOA profile.

 ## Input data streams
**Robot displacement:** The toolbox uses the estimated pose of a robot in its local reference frame to calculate displacement. Any local inertial sensor can be used as long as the input is provided in the following format (minimum requirement):
```
{sec,nsec,x,y,z,qx,qy,qz,qw}
``` 
where sec and nsec refer the local timestamp in seconds and nanoseconds respectively; {x,y,z} are the estimated position coordinates form the sensor. The toolbox currently uses a csv file to read the estimated pose. Our experiments used the pose estimates form the Intel T265 tracking camera, Turtlebot3 Waffle's odometry and Optitrack motion capture system (we use their ROS packages to stream the pose data and modify our robot ROS control code to save the pose data in a csv file). The toolbox running independently of the control code then uses the csv file as one of the inputs. To modify the behavior of the core C++ parsing, refer the function [formatTrajectory_v2](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L655-L778) in the source code. 

**CSI data:** It is a matrix of dimension [*M* x *scnum*] where *M* is the number of WiFi (5 GHz) packets and *scnum* is the number of [*signal subcarriers*](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#signal-sub-carriers). We used the Intel 5300 card for our experiments; it exposes 30 subcarriers. To collect CSI data for this card, we use the modified version of the Linux 802.11n CSI toolbox. Details about the driver installation and required hardware for using Intel 5300 WiFi card are available [here](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Intel-5300-WiFi-card). Details on parsing CSI data can be found in the [readCsiData](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L49-L172) function in the source code.
 

## Computation Module
The core library is a C++ framework comprising of four sub-modules as described below. These functionalities are also accessible via the python wrapper. It provides bindings to the core library so that the toolbox functionalities can be accessible to any python based framework. The main C++ function in the source code is [calculate_AOA_profile](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Module.cpp#L148-L362).

### Initialization and Precomputation Module
Initializes parameters based on input configuration file for easy switching between a multitude of processing options, enabling debugging messages and visualization files for output as well as well as precomputes a part of calculation of the (*steering vector*)[https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#steering-vector] for faster online computation. A complete description of the config file parameter can be found [here](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Configuration-File-parameters).

### CSI Processor
Handles the processing CSI data to extract signal phase. To calculate AOA for each transmitting robot, this module filters CSI data unique to a pair of receiving and transmitting robots and then uses the *Channel reciprocity* to cancel out *Carrier Frequency Offset* ([CFO](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#cfo)). 

*Correcting CFO:* By using the frame-id embedded in the payload of the communicated packets the this modules can pair the transmitted and received packets for cancelling out CFO.

*Estimating channel phase using minimal processing:* The CSI data is comprised of multiple subcarriers each varying slightly in phase form the other. A full usage of this information would require computing and combining the [AOA profiles](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#aoa-profile) for each subcarrier leading to high processing overhead. Hence, the toolbox interpolates the phase across the sub-carriers to reduce the utilization of multi-dimensional phase to a scalar value corresponding to the true center frequency. This also increase phase accuracy by averaging out any errors in individual subcarrier phase measurements.

Implementation details can be found in the function [getForwardReverseChannelcounter](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L445-L520) in the source code.

### Displacement Processor
Calculates robot displacement from a subset of poses corresponding to the WiFi signal measurements to emulate a virtual antenna array. Given the difference in data streaming frequency of WiFi packets (minimum 100 Hz) and pose estimation, not all the positions of the receiving robot correspond to a WiFi channel measurement. Hence, the module interpolates these missing positions (indicated by bold orange line in architecture diagram) to ensures that for each channel measurement, there exists a corresponding position measurement. The functions that enable this are [returnClosestIndices](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L788-L831) and [interpolate](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Util.cpp#L839-L900).

### AOA profile computation
This module uses the processed channel measurements and displacement from interpolated positions to compute AOA profile using the Bartlett estimator. The core function for the algorithm is [compute_profile_bartlett_multithread](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/894a16bf67f8ed527fd457b3a778a30eb258cbae/src/WSR_Module.cpp#L420-L635) 


## Output Visualization
When the debug flag is enabled in the config file, intermediate and final outputs are saved. These include packet transmission along a robot's displacement (for checking packet distribution) and the AOA profile. Additional references to the scripts that enable visualization can be found in the [WSR-Toolbox-Cpp repository's readme](https://github.com/Harvard-REACT/WSR-Toolbox-cpp#visualization).



