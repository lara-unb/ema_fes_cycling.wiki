Welcome to the ema_fes_cycling wiki!


**How to set up and run it on Ubuntu 16.04 LTS and ROS Kinetic**

First of all, open the terminal and type the following command to create a folder.

`mkdir ~/git/`
 

Using git through the terminal or any git service of your choice (eg. GitKraken), clone the "ema_fes_cycling" repository to the local machine being used. Along with this repository, it's necessary to clone "ema_common_msgs" and "yostlabs_3space_imu" as well and have all three in the git folder you created. (--include what those two do)


Now it's time to install ROS Kinetic using the following tutorial:

http://wiki.ros.org/Installation/Ubuntu

The tutorial is pretty straight forward but there're some tips to speed it up:


In the "Configure your Ubuntu repositories" section, click on the link provided and just make sure that your "Ubuntu Software Tab" looks the same. It's basically what ROS tutorial wants you to do.

The next steps are done in the Terminal so make sure to have the account password to run "sudo" commands.

In the Installation section, it says "Desktop-Full Install: (Recommended)". Unless you have specific reasons not to do so, install this one.

Next step is to check the installation using the following tutorial:

http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment


After this tutorial it might be necessary to create symbolic links of each folder ("ema_common_msgs", "ema_fes_cycling", "yostlabs_3space_imu") if you don't want to keep copies of these files on the actual "ROS folder" (catkin_ws). That's very handy because you can have both the "ROS folder" and a git folder, where you keep the repositories' versioning. To do that symbolic link for each folder, execute: (Supposing you created the ~/git/ folder in the first steps and ~/catkin_ws/ is your "ROS folder")

`cd ~/catkin_ws/src`

`ln -s ~/git/ema_common_msgs`

`ln -s ~/git/ema_fes_cycling`

`ln -s ~/git/yostlabs_3space_imu`

A symbolic link is also known as an alias, it's the same as right clicking over a folder, "Make alias", and moving it to the desired path.


Now, you're going to follow step 4 (Building a catkin workspace and sourcing the setup file) of this tutorial:
http://wiki.ros.org/ROS/Tutorials/CreatingPackage

Only step 4 is necessary.

A "Permission denied" error might happen after "catkin_make". It'll look something like this:
`/ home / <computer_name> / catkin_ws / build / ema_fes_cycling / setup_custom_pythonpath.sh: 5: exec: / home / <computer_name> / catkin_ws / src / ema_fes_cycling / cfg / Tutorials.cfg: Permission denied`


To fix that, check the file permissions:

`ls -al ~/catkin_ws/src/ema_fes_cycling/cfg/Tutorials.cfg`


Then change it with:

`chmod +x ~/catkin_ws/src/ema_fes_cycling/cfg/Tutorials.cfg`


Don't forget to do that for every file that presented an error after "catkin_make". When that's done, come back to step 4 of that tutorial and execute it again. Hopefully all the errors are gone!


Now it's time to see how the computer identifies the stimulator and the dongle. For that go to the "dev" folder and check its content, that's where all the connected devices will show up. Use the following commands:

`ls /dev/`

Do it once, connect the device, do it again and compare both lists. Do it for both the dongle and the stimulator. Probably the dongle will be on port "ttyACM0" and the stimulator on "ttyUSB0", so check the "ema_fes_cycling/config/imu.yaml" and "ema_fes_cycling/config/stimulator.yaml" files to see if those match. If not, change it accordingly.
Another thing to check on "imu.yaml" is the test mode (## 1 Wireless streaming test ##) and the "wireless_id: {'pedal': 1}" where the number must match the IMU number for that dongle's table. In this case, IMU #1. There must be no spaces before the beginning of each 'uncommented' line, this might cause some errors, so check for that as well.


After that, you should be good to go! Open a terminal window and run:

`roscore`


On another terminal window, run:

`roslaunch ema_fes_cycling trike.launch`


And on another one run rqt to visualize plots and dynamic configure the variables.

