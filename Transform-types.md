This page lists what exactly OCVWarp does. It reads a video, transforms it in one of the ways listed below, and writes it back as a video file. 

The latest list of transform types is at [transformtype.txt](https://github.com/hn-88/OCVWarp/blob/v2.00/build/transformtype.txt). 

The transform type parameter in OCVWarp.ini can have the following values.

### 0  for Equirectangular 360 video to a 360 degree fisheye video
For example, this scene from [Paul's](http://paulbourke.net/) [360 youtube video](https://www.youtube.com/watch?v=F8ipMX_HfBw)

![Source video screenshot](https://raw.githubusercontent.com/hn-88/OCVWarpWikiImages/master/Screenshot%20from%20East%20Perth%20Harbour%20ghosts.jpg)

can become something like

![Source video screenshot](https://raw.githubusercontent.com/hn-88/OCVWarpWikiImages/master/Screenshot0F.jpg)

The view angle can be changed with keyboard commands h, u, k, m or with the ini file anglex angley parameters. The above view was with anglex=0.0, angley=-90.0 So, changing anglex to 90.0, we get the following.

![Source video screenshot](https://raw.githubusercontent.com/hn-88/OCVWarpWikiImages/master/Screenshot0x90F.jpg)

and so on. 

### 1  for EquirectTo180Fisheye

2  for 360FisheyeToEquirect
3  for 180FisheyeToEquirect
4  for 180Fisheye (fulldome) to warped file similar to TGAWarp at http://paulbourke.net/dome/tgawarp/ - this requires a map file similar to the included EP_xyuv_1920.map.
5  for Equirect to warped file - equivalent to doing 1 followed by 4