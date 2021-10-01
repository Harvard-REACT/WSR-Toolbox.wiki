These results were obtained for the data collected during our [hardware experiments](https://github.com/Harvard-REACT/WSR-Toolbox-Dataset). Different computation configurations can be selected by varying the parameters in the [config file](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Configuration-File-parameters). We analyze four configurations:
- Default: *nphi* = 360 , *ntheta* = 180, *sub_sample_channel_data* = False.
- Low Res: *nphi* = 180 , *ntheta* = 90, *sub_sample_channel_data* = False.
- Sub-sample: *nphi* = 360 , *ntheta* = 180, *sub_sample_channel_data* = True.
- Low-and-Sub: *nphi* = 180 , *ntheta* = 90, *sub_sample_channel_data* = True.

**For results using default configuration, please refer [here](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Relative-Bearing-Accuracy)**

## Accuracy comparison between different configuration

The overall comparison between different configurations is as follows:

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/need_to_add.png" width="400" 
height="350" />&nbsp;

## Runtime performance for different configurations

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/need_to_add.png" width="400" 
height="350" />&nbsp;

## Results of 2D robot displacement using *Low-and-Sub* configuration

<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_gt_with_rejection.png" width="400" height="350" />&nbsp;
<img src="https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/exp_results/aoa_accuracy_est_disp_with_rejection.png" width="400" height="350" />

## Results of 3D robot displacement using *Low-and-Sub* configuration
Coming soon!!