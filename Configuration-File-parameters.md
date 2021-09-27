Explains the various user-defined parameters and flags in the configuration file of the Toolbox. A sample configuration file is shown [here](https://github.com/Harvard-REACT/WSR-Toolbox-cpp/blob/main/config/config_3D_SAR.json).

## Computation
| Parameter/Flag   | Description | Default value |
| ----------- | ----------- | ----------- |
| channel     | Wireless channel used in the 5.0 GHz range. The center frequency is automatically calculated in the code. Check the range of channel values in 20Mhz range here [here](https://en.wikipedia.org/wiki/List_of_WLAN_channels#5_GHz_(802.11a/h/j/n/ac/ax)). Recommended to use channels > 100. | 104 |
| nphi        | Denotes resolution of the profile in the azimuth (x-y plane).|360|
| ntheta        | Denotes resolution of the profile in the elevation (x-z plane).|180|
| phi_min        | Smallest value of angle in azimuth (x-y plane)|-180|
| phi_max        | Largest values of the angle in azimuth (x-y plane)|180|
| theta_min        | Smallest value of angle in elevation (x-z plane))|0|
| theta_max        | Largest values of the angle in elevation (x-y plane)|180|
| max_packets_to_process | Maximum number of CSI data packets to use for computing AOA|1000|
| min_packets_to_process | Minimum number of CSI data packets to use for computing AOA|1|
| use_max_packets_threshold | Boolean flag to enable/disable using max_packets_to_process threshold |false|
| multi_threading | Boolean flag to enable/disable multi-threading for during AOA profile computation.|true|
| interpolate_phase | Boolean flag to enable/disable phase interpolation|true|
| trajectory_type | Type of robot motion (2D/3D)|2D|
| sub_sample_channel_data |  Boolean flag to enable/disable using 50% of CSI data packets (every alternate one) for AOA computation|false|
| antenna_position_offset | Set the offset of the antenna [x,y,z] wrt the center of the pose estimation center axis.|[x,y,z]|
| use_packet_id |  Boolean flag to enable/disable usage of packet id for matching forward (CSI data collected by transmitting robot) and reverse packets (CSI data collected by receiving robot). Provided to support legacy data of timestamp based matching.| true|


## Input Data information
| Parameter/Flag   | Description |
| ----------- | ----------- |
| input_TX_channel_csi_fn      | The CSI file collected for each of the neighboring transmitting robot. The details of the transmitting robot includes is mac_id and the location of the file. Please refer [this section](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Collecting-first-sample) for an example of how CSI data can be collected.|
| input_trajectory_csv_fn_rx   | The csv file corresponding to the displacement information of the receiving robot. Please refer [this section](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/System-Architecture#input-data-streams) for the details on the csv file format.        |
|output_aoa_profile_path | By default, set to same as debug directory. Will be deprecated in the future.|
| debug_dir | Directory location to save intermediate data files that can be used for debugging. Information about the intermediate files and how to visualize them is available [here](https://github.com/Harvard-REACT/WSR-Toolbox-cpp#visualization) |
| input_trajectory_csv_fn_tx | The csv file corresponding to the displacement information of the transmitting robot ([WIP](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/wsr_1.0.0_release)) |
|use_relative_trajectory | Use when both transmitting and receiving robots are moving. ([WIP](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/wsr_1.0.0_release)) |
|input_dir | Used for synchronizing with robot control code |
| output_dir |  Used for synchronizing with robot control code |

## Miscellaneous
| Parameter/Flag   | Description |
| ----------- | ----------- |
| normalize_profile | Boolean flag to enable/disable profile normalization | true|
| top_N_magnitude | Minumum magnitude of a peak with respect to the top peak (in precentage) in order to be considered in top N peaks. Default = 40. Related discussion is available [here](https://github.com/Harvard-REACT/WSR-Toolbox/wiki/Terminology#aoa-profile) |
| topN_count | Returns *Top N* strongest multipath peaks in the AOA profile that are atleast k% (top_N_magnitude) of the max AOA peak. | 5 |
| debug | Boolean flag to enable/disable debug messages in the terminal.| true |
| peak_radius | radius around a *Top N* peak associated with the peaks grating lobes. This ignores any new candidate peak for Top N that is within such a radius.| 4 |
| time_offset | Offset for time difference (micro seconds) on transmitting and receiving robot. Provided to support legacy data processing and will be deprecated in future. | 10e-6|
| time_threshold | Maximum threshold of time difference (micro seconds) between forward and reverse packets during packet matching. Provided to support legacy data processing and will be deprecated in future.| 600e-6|

**Note**: The parameters or flags in the configuration file mentioned below are deprecated and will be removed from subsequent releases.
```
c, bandwidth, centerfreq_108, subCarrier, fastFlag, plotFlag, nfft, tauSteps, 
scnum_start, scnum_end, multple_sub_carriers, tau_min, tau_max, speedFlag,
 refineFlag, use_magic_mac, Magic_MAC_ID.
```
