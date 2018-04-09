As an interesting side outcome of this project, we've found out that generation of template-to-image cross-correlation maps can serve as a rod enhancement filter. So it was added a separate macro (_rods_enhancement_filter_v_0.1.ijm_).

What it does is generates normalized cross-correlation maps between all template orientations and original image, puts them to stack and generated z-projection (user defined type).  

Parameters window looks the same, apart from additional choice dialog for the type of z-projection:   
![parameters](http://katpyxa.info/software/rods_detection/rods_enhancement.png)

Here is "_Maximum intensity projection_" filtering of example movie: 

![filter MAX example](http://katpyxa.info/software/rods_detection/filter_MAX.gif)   

One can try it with different projection options.