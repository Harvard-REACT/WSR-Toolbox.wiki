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
| use_packet_id |  Boolean flag to enable/disable usage of packet id for matching forward (CSI data collected by transmitting robot) and reverse packets (CSI data collected by receiving robot).| true|


## Input Data information
| Parameter/Flag   | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |

## Miscellaneous
| Parameter   | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |


