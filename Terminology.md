Users are recommended to refer our paper [*Toolbox  Release:  A  WiFi-Based  Relative  Bearing  Sensor  for  Robotics*]() for more context about these terms.  

### AOA profile
![Sample-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/real_aoa_profile.png)

A wireless signal transmitted  between robots is attenuated, scattered, and reflected over several paths as it travels through the environment in a phenomenon called *multipath*. We refer to the measurement of these multipaths as an *Angle-of-Arrival (AOA) profile*. This AOA profile reveals information about the robots such as their relative bearing to one another, or their uniqueness.


### Steering Vector
![Sample-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/coordinate_frame.png) 

The phase difference of the signal at the receiving robot *i* is calculated using the *steering vector* *a*(θ,φ,d(t)) that determines array geometry. Angles (φ (azimuth), θ (elevation)) refer to all possible pairs of candidate directions of signal transmitting neighboring robot 'j'. d(t) is the robot *i*'s displacement in R<sup>3</sup> from time t<sub>k</sub> to any time t in [t<sub>k</sub>, t<sub>l</sub>].


### Carrier Frequency Offset (CFO)
As communicating robots *i* and *j* have their own WiFi modules, the signal oscillators inside them have different frequencies with some offset. This leads to time-varying phase offset in the signal phase i.e., Carrier Frequency Offset (CFO), leading to erroneous measurements of the wireless channel. We use *Channel Reciprocity* to correct for CFO. This essentially requires pairing CSI data of WiFi packets broadcasted from robot *i* and *j* almost simultaneously.

### Signal subcarriers
A subcarrier is a sideband of a radio frequency carrier wave, which is modulated to send additional information. There is no physical difference between a carrier and a subcarrier; the "sub" implies that it has been derived from a carrier, which has been amplitude modulated by a steady signal and has a constant frequency relation to it.



