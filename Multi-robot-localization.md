# Testbed Setup
Results related to the released [Dataset](https://github.com/Harvard-REACT/WSR-Toolbox-Dataset) are shown here. For completed details on the testbed setup and localization formulation, please refer our work [**Toolbox  Release:  A  WiFi-Based  Relative  Bearing  Sensor  for  Robotics**](https://arxiv.org/abs/2109.12205).

![Testbed](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/Dataset-1.png)

# Multi-robot Localization results
We assume that all robots *j* in the neighborhood of the localizing robot *i* have known positions. We analyze the localization use case for LOS and NLOS. For NLOS, the following tow configurations are considered 
1. convex-hull: using all 7 robots *j* in the neighborhood of robot *i* this arrangement of robots provides coverage over the convex hull for localizing robot *i*. 
2. non-convex-hull: using 6 robots *j* in the neighborhood of robot *i*. 

We first compute the AOA of all robots online and then run the localization algorithm offline, accounting for outlier rejection as well using a [profile variance](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#profile-variance) threshold of 0.9.

### Results using [Default configuration](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Performance-Tradeoffs)
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/localization/localization_using_groundtruth_displacement.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/localization/localization_using_onboard_sensor_t265.png" width="400" height="350" />

### Results using [Low-and-Sub configuration](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Performance-Tradeoffs)
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/localization/ls_localization_using_groundtruth_displacement.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/localization/ls_localization_using_onboard_sensor_t265.png" width="400" height="350" />