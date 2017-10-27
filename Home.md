# Welcome to the labRemote wiki!
I will try to tabulate possible problems and their corresponding solutions
|  Problem |  Solutions | 
|---|---|
| Cannot Connect to XY station | check if /dev/ttyACM0 is available, if not do ``ls \dev/ttyACM*``; then change the value in line9 in "backend.cpp" |
| Cannot Connect to Z station | check Ethernet.    |
