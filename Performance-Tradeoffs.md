These results were obtained for the data collected during our [hardware experiments](https://github.com/Harvard-REACT/WSR-Toolbox-Dataset). Different computation configurations can be selected by varying the parameters in the [config file](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Configuration-File-parameters). We analyze four configurations:
- Default: *nphi* = 360 , *ntheta* = 180, *sub_sample_channel_data* = False.
- Low Res: *nphi* = 180 , *ntheta* = 90, *sub_sample_channel_data* = False.
- Sub-sample: *nphi* = 360 , *ntheta* = 180, *sub_sample_channel_data* = True.
- Low-and-Sub: *nphi* = 180 , *ntheta* = 90, *sub_sample_channel_data* = True.

**For results using default configuration, please refer [here](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Relative-Bearing-Accuracy)**

## Accuracy comparison between different configuration
Groundtruth displacement was obtained using Optitrack motion capture cameras and estimated displacement using [Intel T265 Tracking camera](https://github.com/IntelRealSense/librealsense/blob/master/doc/t265.md).

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/performance/aoa_accuracy_diff_configs_gt.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/performance/aoa_accuracy_diff_config_est.png" width="400" height="350" />

|  Experiment details  | Default | Low Res | Sub-sample | Low-and-Sub |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Total Samples     | 343 | 343 | 343 | 343 |
| Rejected Samples     |  32| 96 | 31| 96|
| Percentage of Rejected Samples     | 9.32 | 27.9 | 9.0 | 27.9
| Average profile variance     | 0.73 | 0.80 | 0.74 | 0.80 |

The performance of *Low Res* and *Low-and-Sub* configurations can potentially improve by modifying other configuration parameters like *peak_radius*. Additional results for one of the configurations are show below.

### Results of 2D robot displacement using *Low-and-Sub* configuration

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_gt_with_rejection.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_est_disp_with_rejection.png" width="400" height="350" /> 

## Runtime performance for different configurations

The overall comparison between different configurations using a workstation and laptop (baseline) and the on-board computer (UP Squared Board) are as follows:

### Average Computation Time (sec)
|  Configuration  | Processed Packet count | Workstation | Standard Laptop | UP-Squared board|
| ----------- | ----------- | ----------- | ----------- | ---------- | 
| Default | 872 | 0.44 | 0.94 | 6.57 |
| Low-Res | 872 | 0.14 | 0.23 |  1.65 |
| Sub-sample | 436 | 0.23 | 0.47 | 3.20  |
| Low-and-Sub | 436 | 0.07 | 0.12 | 0.85 |

### Average Memory Utilization (GB)
|  Configuration  | Processed Packet count | Workstation | Standard Laptop | UP-Squared board |
| ----------- | ----------- | ----------- | ----------- | ---------- | 
| Default | 872 | 4.81 | 3.89 | 3.82 |
| Low-Res | 872 | 2.35 | 1.43 | 1.35  |
| Sub-sample | 436 | 3.93 | 3.01 | 2.94  |
| Low-and-Sub | 436 | 2.12 | 1.21 | 1.13 |


Platform CPU Details:
1. Workstation ( 64 cores )   
2. Standard Laptop ( 8 cores, Intel Core i7 10th Gen) 
3. UP-Squared board ( 4 cores, Intel Pentium N4200) 

## Results of 3D robot displacement using *Low-and-Sub* configuration
Coming soon!!