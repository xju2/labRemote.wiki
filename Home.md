# Welcome to the labRemote wiki!

## Some parameters.
  * RD53A chip size: width x height = 11.537 x 20.0654 [mm].
  * Stepping size in a wafer: 23.6000 x 28.7998 [mm].
 

## Possible problems.
Look at [settings.js](https://github.com/xju2/labRemote/blob/master/gui/WaferProberGUI/settings.js) to see if settings make sense. 
I will try to tabulate possible problems and their corresponding solutions

|  Problem |  Solution | 
|---|---|
| Cannot Connect to XY station | Maybe the device name is wrong. Try: `ls /dev/ttyACM*`; then change *xy_device* in *settings.js* |
| Cannot Connect to Z station | check Ethernet.    |
| Camera cannot display images | run on terminal `mplayer tv:// -tv driver=v4l2:norm=NTSC:device=/dev/video0:input=0` |

## Python with openCV
OpenCV is compiled with a supported with python in a [conda](https://conda.io/docs/user-guide/tasks/manage-environments.html) environment. It can be activated by:
```unix
source /home/pixel/miniconda3/bin/activate
source activate py3.5
```
Jupyter is also installed. `jupyter notebook`

