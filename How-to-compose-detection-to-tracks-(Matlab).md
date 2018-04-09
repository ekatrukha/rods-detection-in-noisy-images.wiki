### Linking detections to tracks

After detecting rods in each frame using ImageJ macro, you can link detections to tracks in Matlab using modified [Simple Tracker](https://nl.mathworks.com/matlabcentral/fileexchange/34040-simple-tracker) routine from Jean-Yves Tinevez based on Hangarian/Nearest-neighbor linkers (it is located in the folder called _SimpleTrackerOrient_).

The main modification of linker consists in feeding rod's orientation angle as _z_ coordinate. In this way when calculating 3D euclidean distance between two rods in two different frames, it should be shorter between rods with similar orientations (so more preferable). Since angle is a periodic coordinate (unlike _x_,_y_ or _z_), this is taken into account in the code. For example, the distance between rods oriented at 30 an 150 degrees is not 120, but 60 degrees. In addition, to "merge" this "angle distance" to _x_,_y_ distance, additional weight for it is introduced in the _coeff_angle_ variable (by default - 0.3, but can be modified). So the distance between two rods is calculated as 

<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;distance=\sqrt{\left&space;(x_{1}-x_{2}&space;\right&space;)^{2}&plus;\left&space;(y_{1}-y_{2}&space;\right&space;)^{2}&space;&plus;&space;\left&space;(&space;\left&space;(angle_{1}-angle_{2}&space;\right&space;)*coeff\_angle&space;\right&space;)^{2}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;distance=\sqrt{\left&space;(x_{1}-x_{2}&space;\right&space;)^{2}&plus;\left&space;(y_{1}-y_{2}&space;\right&space;)^{2}&space;&plus;&space;\left&space;(&space;\left&space;(angle_{1}-angle_{2}&space;\right&space;)*coeff\_angle&space;\right&space;)^{2}}" title="distance=\sqrt{\left (x_{1}-x_{2} \right )^{2}+\left (y_{1}-y_{2} \right )^{2} + \left ( \left (angle_{1}-angle_{2} \right )*coeff\_angle \right )^{2}}" /></a>

After downloading Matlab part, make sure to add _SimpleTrackerOrient_ to path, so that it can see the code (right click in file view dialog _Add to Path->Selected folders_).    
The tracking part is located at **_p1_tracking_rods.m_** file. Main parameters:
* _coeff\_angle_ - weight of orientation angle difference;
* _max\_linking\_distance_ - in pixels, maximum distance between detections in consecutive frames calculated according to the formula above;
* _max\_gap\_closing_ - gap in the track, i.e. maximum number of frames where detections can be missed.

Results of tracking are stored in _trackfin_ cell array, one track per cell (_time, x, y, angle_ columns).   
In addition, for visualization purposes tracks are exported to the same folder with the name + _"\_tracks.mdf"_ suffix in [MTrackJ](https://imagescience.org/meijering/software/mtrackj/) format. So you can see and correct them in ImageJ.

### Finding tracks with directional runs

Additional routine in the **_p2_find_tracks_directional.m_** file can locate tracks that contain "directional runs", i.e. tracks that contain processive movements segments. It is based on the method proposed and described in [this publication](https://www.nature.com/articles/ncomms14772). In short, cosine of angle between two consecutive displacements is calculated for all trajectories. Further, routine looks for segments where is remains above a threshold value (typically 0.6, which corresponds to +/- 53 degrees cone looking forward).  
Main parameters are:
* _threshold_ - minimum threshold value for cosine of angle between two consecutive displacements;
* _dDisplThresh_ - minimum displacement during a processive run in pixels;
* _nSeqTreshold_ - minimum duration of a processive run in frames.

Final output consists of new _tracks_ cell array with tracks and _runTracksindex_ array containing indexes of tracks with directional runs segments. In addition, tracks are exported to the same folder with the name + _"\_tracks2color.mdf"_ suffix in [MTrackJ](https://imagescience.org/meijering/software/mtrackj/) format and split to two clusters. Cluster 1 tracks contain directional runs, while Cluster 2 do not. To see them in MTrackJ, click _Displaying->Coloring: Per cluster_.

In the end, provided example "_test_short.tif_" should look like this:   

![tracks_and_detections](http://katpyxa.info/software/rods_detection/test_short_detections_n_tracks.gif)
