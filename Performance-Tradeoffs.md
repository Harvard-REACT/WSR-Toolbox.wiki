Different computation configuration can be selected by varying the parameters in the [config file](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Configuration-File-parameters)
- Default: *nphi* = 360 , *ntheta* = 180, *sub_sample_channel_data* = False.
- Low Res: *nphi* = 180 , *ntheta* = 90, *sub_sample_channel_data* = False.
- Sub-sample: *nphi* = 360 , *ntheta* = 180, *sub_sample_channel_data* = True.
- Low-and-Sub: *nphi* = 180 , *ntheta* = 90, *sub_sample_channel_data* = True.

## Results of 2D robot displacement
AOA accuracy results using the configuration *Low-and-Sub* are shown below:

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_gt_with_rejection.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_est_disp_with_rejection.png" width="400" height="350" />

The overall comparison between different configurations is as follows:

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/need_to_add.png" width="400" 
height="350" />&nbsp;


## Results of 3D robot displacement
Coming soon!!