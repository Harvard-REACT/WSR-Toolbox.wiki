This page shows results published as part of our work [**Toolbox  Release:  A  WiFi-Based  Relative  Bearing  Sensor  for  Robotics**](https://arxiv.org/abs/2109.12205). The accuracy of estimated relative bearing (i.e AOA) returned by our toolbox is impacted by the error in displacement estimation from an on-board inertial sensor. Following results show the obtained AOA accuracy during [our hardware experiments](https://github.com/Harvard-REACT/WSR-Toolbox-Dataset) when using both groundtruth displacement and estimated displacement (using [Intel T265 Tracking camera](https://github.com/IntelRealSense/librealsense/blob/master/doc/t265.md)). For robot displacement in 2D only azimuth AOA is considered; the [AOA profile](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#aoa-profile) is *flattened* along the elevation direction.  

**Note**: Internal code logic for AOA error and some bug fixes were made to improve AOA accuracy and the updated results will be updated in the paper after the first review.

# Testbed Setup
![Testbed](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/Dataset-1.png)

# Relative Bearing Accuracy
## Using 2D robot displacement
### AOA accuracy
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_gt_no_rejection.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_estimated_displacement_no_rejection.png" width="400" height="350" />

As seen from the above results, the standard deviation for AOA accuracy is high for NLOS. This is also partly due to presence of more multipath peaks in the [AOA profile](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#aoa-profile) making estimation of AOA difficult. Hence we use the [profile variance](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#profile-variance) to determine whether the obtained AOA is a potential outlier or not.

### Profile variance
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/high_variance_profile.png" width="400" height="200" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/low-variance_profile.png" width="400" height="200" />

The profile on the left is typical example of a high variance profile while the one on the right resembles a low variance profile. The cumulative results for AOA accuracy vs profile variance are shown below.

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/accuracy_vs_variance_using_gt_displacement.png" width="400" height="400" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/accuracy_vs_variance_using_estimated_displacement.png" width="400" height="400" />

Related stats as are follows:
1. When using groundtruth displacement
```
LOS
Rejected samples = 0.6%
Mean error for rejected LOS samples 5.711851119995117 degrees
Median error for rejected LOS samples 5.711851119995117 degrees

NLOS
Rejected samples = 10%
Mean error for rejected NLOS samples 80.17779336869717 degrees
Median error for rejected NLOS samples 73.12239074707031 degrees
```

2. When using estimated displacement
```
LOS:
Rejected sampled = 0.3%
Mean error for rejected LOS samples 2.526263952255249 degrees
Median error for rejected LOS samples 2.526263952255249 degrees

NLOS:
Rejected samples = 10%
Mean error for rejected NLOS samples 77.66558815132488 degrees
Median error for rejected NLOS samples 78.47801971435547 degrees
```
We use a profile variance threshold of 0.9; any sample with a variance greater than this is treated as an outlier. Indeed we see that the mean and standard deviation of rejected samples has very error.
 
### AOA accuracy after rejecting outliers using profile variance
Improvement is observed in AOA accuracy after applying outlier rejection for both groundtruth displacement (left) and estimated displacement (right).

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_gt_with_rejection.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_est_disp_with_rejection.png" width="400" height="350" />

## Using 3D robot Displacement
Coming Soon!!

# Performance results
1. Error plot Same as paper

# Multi-robot Localization results
**Need to be updated.**
We assume that all robots j in Ni have known positions and can use senors like compass to align their orientation towards true North direction. For our experiments, robots j use the coordinate frame of the motion capture system. 