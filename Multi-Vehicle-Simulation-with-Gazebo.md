Source:https://dev.px4.io/en/simulation/multi-vehicle-simulation.html

Requirement(請直接參見以上網址）:

1.ROS with Gazebo

2.Mavros package

3.PX4/Firmware

請先設置好以上的環境

[註]Firmware要在 ～/src 裡面git clone，目前發現git clone下來的東西和github上的東西不同，待查證中。

以下開始

**cd ~/src/Firmware**

**https://dev.px4.io/en/simulation/multi-vehicle-simulation.html**   \\更新子模組

**make posix_sitl_default**

**make posix_sitl_default sitl_gazebo**

**source Tools/setup_gazebo.bash $(pwd) $(pwd)/build/posix_sitl_default**

**export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd):$(pwd)/Tools/sitl_gazebo**  \\以上兩行括號裡面的東西不是叫你要打東西進去，不要動！直接輸入即可

**roslaunch px4 multi_uav_mavros_sitl.launch** 

沒錯，這時候可以看到終端機開了三個PX4_SITL，Gazebo裡出現了三台iris

待續........