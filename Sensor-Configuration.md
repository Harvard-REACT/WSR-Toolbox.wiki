\noindent We note that our toolbox is compatible with any pose estimation sensors or framework as long as the displacement input is provided in ther required format~\cite{Qin2017VINSMonoAR,Rosinol20icra-Kimera}. The related benchmarks the performance of our toolbox with such frameworks and other commercial WiFi cards the expose CSI data~\cite{nexmon-csitoolbox} is left for future work. #move to manual.

We note that the displacement of the radio antenna needs to be calculated. A configuration file parameter enables updating the offset
between center of robot body and the antenna.

Additional results pertaining to AOA accuracy are available at the toolbox’s github repository page.

We assume that all robots j 2 Ni have known positions and can use senors like compass to align their orientation towards true North direction. For our experiments, robots j use the coordinate frame of the motion capture system. Localization Algorithm: We use a least-square


\noindent \textbf{Channel measurement with minimal inter-robot communication.} The WSR toolbox uses phase information that can be retrieved from CSI data. To enable this capability, we also release the modified version of Intel 5300 card WiFi driver, that was first released with Linux 802.11n CSI Tool~\cite{Halperin_csitool}. The MAC ID of a robot is encoded in header of WiFi packets broadcasted from it to enable unique identification. The driver modification also allows robot $j$ to immediately auto-transmit packets when it detects a broadcasted packet from robot $i$. We note that every robot in the team needs to install the modified WiFi driver on their on-board computers to facilitate collection of CSI data. 


### Multipath discussion
Regarding the top N - we might get some more questions on how to determine the number of paths owing to true multipath versus noise.  This is a tough question and is one that other estimators must deal with, for example MUSIC.  Swarun do you remember how MUSIC deals with this issue?  I believe that they take the largest eigenvalues of the denominator term and assume these are the signal paths and everything else is noise. 

In either case, in practical settings there is usually a big difference between the magnitude of the multipath peaks and peaks owing to noise. Usually all true peaks are close to each other in magnitude -- often times even within 10%. So even if a user selects 40% as the threshold and N=5 for the number of top peaks, if there is only one main path then the profile will return only one peak. This is assuming that the profile is not too noisy - which is why you use the variance to reject noisy profiles.  

So if you do decide to discuss this more then I would suggest doing so in the Multipath section - not in the Other Applications section. And you could say that multiple peaks can occur in the AOA profile due to either noise or true multipath. At times this distinction is difficult to make but in practice true multipath peaks are similar in magnitude and thus you only select the top N angles from those peaks that are at most XX% as large as the top peak where XX is a user defined parameter but even 10% would show good performance for true multipath. This also motivates finding ways to automatically reject AOA profiles where there are many similar height peaks, namely, where the AOA profile experiences high variance... 