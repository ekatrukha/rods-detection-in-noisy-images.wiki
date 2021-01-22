To use this plugin you will need to have an [ImageJ](http://rsbweb.nih.gov/ij/download.html) or [Fiji](http://fiji.sc/Installation) installed on your computer.   

(**NB!**) In addition, you will need to install [Template matching](https://sites.google.com/site/qingzongtseng/template-matching-ij-plugin#install) plugin.

After downloading repository on your hard drive, open image or movie that you'd like to analyze in ImageJ and in menu navigate to _Plugins->Macros->Run..._ and choose '_rods_detection_in_noisy_images_v_0.2.ijm_' file.
The following dialog should appear:   

![detection parameters dialog](http://katpyxa.info/software/rods_detection/detection_parameters.png)   

These are parameters of rods detection:

* _Average rod length (px)_ - approximate average length of rods in pixels
* _Rod width (SD of PSF, px)_ - width of rods. Choose empirically depending on detection. It is expressed as SD of Gaussian fitted to the transverse profile.
* _Template angle step (degrees)_ - how many intermediate rods orientation will be detected (in the range from 0 till 180 degree). For example, value of 30 degree will produce six rods orientations: 0, 30, 60, 90, 120, 150 degrees. The less this number, the more precise detection will be (and the longer it will take to process a movie).
* _Intensity threshold (in noise SD, around 3-7)_ - decrease this value to detect dimmer rods and increase it if there are too many false detections. Formally it is threshold in SD of cross-correlation images between template and original image (see [[How does detection work?]] section).
* _Show rejected detections in overlay?_ - will add to ImageJ [overlay](https://imagej.nih.gov/ij/docs/guide/146-11.html) detections that were rejected (they are still present in results table, but not in the [ROI Manager](https://imagej.nih.gov/ij/docs/guide/146-30.html#sub:ROI-Manager...), see below). Rejection of detection happens when better fitted orientation of rod is detected in the same position. 

Click 'OK' to start detection. The macro will report its progress in the _Log_ window (current slice and template rotation angle).

### Detection results

After the end of macro execution, all detected rods are added as line ROIs to [ROI Manager](https://imagej.nih.gov/ij/docs/guide/146-30.html#sub:ROI-Manager...) at each corresponding frame/slice. You can see them by activating '_Show All_' checkbox in ROI manager. You can add them to overlay using _Image->Overlay->From ROI Manager_ command.   

![detection example](http://katpyxa.info/software/rods_detection/detection_example.png)

Detection results will be presented in [Results table](https://imagej.nih.gov/ij/docs/guide/146-22.html) with following columns (**important ones are marked in bold**):
* _X\_,Y\_corr\_coord(px)_ - coordinates of detections in correlation map image. It is a technical information used by macro;
* _**X\_,Y\_image\_coord(px)**_ - coordinates of detections in original image. Coordinates correspond to the middle of the rod (line segment);
* _correl_ - cross-correlation value between template and image at the detected position. It characterizes the quality of template image of the rod fit.
* _**angle(degrees)**_ - rotation angle of the detected rod. The angle is measured in degrees and calculated from 0 being vertical line and then rotating counterclockwise (see [this gif](http://katpyxa.info/software/rods_detection/angles_template.gif));
* _fit\_SD\_corr(px)_ - transverse width of line detection at the correlation image derived from Gaussian fit. It is a technical information used by macro;
* _fit\_R2_ - quality of Gaussian fit to determine transverse width of line detection at the correlation image. It is a technical information used by macro;
* _**status**_ - defines if it is "true" (value 0) or rejected detection (value 1 or 2). Rejected detection happens if there is better detection on top of it (with better _correl_ value). When importing results, rejected detections should be ignored or omitted.
* _**Slice**_ - frame/slice number of the original movie for specific detection.
* **_ROI\_Number_** - number of corresponding detection ROI in the ROI manager. It is equal to zero for rejected detections.

In the end, provided example "_test_short.tif_" should look like this:   
![test detections](http://katpyxa.info/software/rods_detection/test_short_detections.gif)