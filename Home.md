# Welcome to the labRemote wiki!
Look at [settings.js](https://github.com/xju2/labRemote/blob/master/gui/WaferProberGUI/settings.js) to see if settings make sense. 
I will try to tabulate possible problems and their corresponding solutions

|  Problem |  Solution | 
|---|---|
| Cannot Connect to XY station | `ls /dev/ttyACM*`; then change *xy_device* in *settings.js* |
| Cannot Connect to Z station | check Ethernet.    |
| Camera cannot display images | run on terminal `mplayer tv:// -tv driver=v4l2:norm=NTSC:device=/dev/video0:input=0` |
