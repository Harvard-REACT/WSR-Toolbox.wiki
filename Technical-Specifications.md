This page details the technical details of the WSR toolbox components. These will be updated periodically to reflect the most recent toolbox release version.

![Sample-hardware-connection](https://github.com/Harvard-REACT/WSR-Toolbox/blob/main/figs/system_architecture.png)  

Any inertial sensor can be used as long as the input is provided in csv file in the following format:
```
{sec,nsec,x,y,z,yaw,pitch}
``` 
where sec and nsec refer the local timestamp in seconds and nanoseconds respectively; {x,y,z} are the position coordinates.

