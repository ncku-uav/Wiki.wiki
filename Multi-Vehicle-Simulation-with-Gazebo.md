Source:https://dev.px4.io/en/simulation/multi-vehicle-simulation.html

Requirement(請直接參見以上網址）:

1.ROS with Gazebo

2.Mavros package

3.PX4/Firmware

請先設置好以上的環境

[註]Firmware要在 ～/src 裡面git clone，目前發現git clone下來的東西和github上的東西不同，待查證中。

以下開始

**cd ~/src/Firmware**

**git submodule update --init --recursive**   \\更新子模組

**make posix_sitl_default**

**make posix_sitl_default sitl_gazebo**

**source Tools/setup_gazebo.bash $(pwd) $(pwd)/build/posix_sitl_default**

**export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd):$(pwd)/Tools/sitl_gazebo**  \\以上兩行括號裡面的東西不是叫你要打東西進去，不要動！直接輸入即可

**roslaunch px4 multi_uav_mavros_sitl.launch** 

沒錯，這時候可以看到終端機開了三個PX4_SITL，Gazebo裡出現了三台iris

![1](https://i.imgur.com/neDqskF.jpg)

**<疑難排解>**

1.若您做到了最後一行出現了這個

![1](https://i.imgur.com/UUxrf2u.jpg)

您可以嘗試兩個方法（請照順序且做完一個馬上重新測試）

(1)去cd到您catkin_ws的位置，輸入**catkin_make**。此時若出現這個

![1](https://i.imgur.com/aVE7aJj.jpg)

請到catkin_ws裡資料夾名後面有“_isolated”的資料夾拉出去（自己備份）然後回到終端機改用**catkin_build**

(2)去家目錄，按Crtl+h，把隱藏檔弄出來。打開”.bashrc”，拉到最後一行，加入以下這段

**source ~/catkin_ws/devel/setup.bash**

待續........