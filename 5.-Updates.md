cfg:

http://wiki.ros.org/dynamic_reconfigure/Tutorials/HowToWriteYourFirstCfgFile

http://wiki.ros.org/dynamic_reconfigure/Reviews/7-1-11_groups

http://docs.ros.org/kinetic/api/rosparam_handler/html/annotated.html

https://github.com/cbandera/rosparam_handler/blob/develop/doc/HowToWriteYourFirstParamsFile.md

https://answers.ros.org/question/213305/dynamic_reconfigure-group-defaults/

https://answers.ros.org/question/292016/using-groups-with-dynamic_reconfigure-rqt_reconfigure/

https://github.com/ros-drivers/hokuyo_node/blob/indigo-devel/cfg/Hokuyo.cfg



Organize the dynamic server with groups and define more parameters (muscles, freq, pulse width, ports)

Include more channels

`control_node.py` buttons, states
- If angle < left_angle_max parameter, no need to calculate. Implement this.

`imu.py` tare with specific orientation

- ver como funciona logging

rqt --perspective-file git/ema_fes_cycling/EMA_Trike.perspective