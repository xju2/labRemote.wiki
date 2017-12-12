# Welcome to the labRemote wiki!

## Some parameters.
  * RD53A chip size: width x height = 11.537 x 20.0654 [mm].
  * Stepping size in a wafer: 23.6000 x 28.7998 [mm].
  * Wire bond pads at bottom: 58 x 86 [&mu;m], with 100 &mu;m pitch; ones at top for 'dedicated measurements' with 200 &mu;m pitch.
  * Chip Matrix: 192 x 400 pixels of 50 &mu;m x 50 &mu;m.
  * Image size: 640 x 480 [pixels].
  * Length per image-pixel: 
     * for magnification of 2x: 2 &mu;m/pixel; 
     * for magnification of 50x: 46 &mu;m / 480 pixel = 95.8 nm/pixel
  * Typical in contact position: <span style="color:red">z = 5.735 mm</span>
 

## Possible problems.
Look at [settings.js](https://github.com/xju2/labRemote/blob/master/gui/WaferProberGUI/settings.js) to see if settings make sense. 
I will try to tabulate possible problems and their corresponding solutions

|  Problem |  Solution | 
|---|---|
| Cannot Connect to XY station | Maybe the device name is wrong. Try: `ls /dev/ttyACM*`; then change *xy_device* in *settings.js* |
| Cannot Connect to Z station | check Ethernet.    |
| Camera cannot display images | run on terminal `mplayer tv:// -tv driver=v4l2:norm=NTSC:device=/dev/video0:input=0` |

## Python with openCV
OpenCV is compiled with a support of python in a [conda](https://conda.io/docs/user-guide/tasks/manage-environments.html) environment. It can be activated by:
```unix
source /home/pixel/miniconda3/bin/activate
source activate py3.5
```
Jupyter is also installed. `jupyter notebook`

