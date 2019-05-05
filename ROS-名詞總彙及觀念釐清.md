**<前言>**

去家目錄，按Crtl+h，把隱藏檔弄出來。打開”.bashrc”，拉到最後一行，加入以下這段

**source ~/catkin_ws/devel/setup.bash**

如此以來就不用每次在終端機source囉～

**<ROS 資料夾結構>**

1.**/opt/ros** ==>在root裡面，東西不太能改，載東西要靠**sudo apt-get** 

2.**~/catkin_ws/src** ==>自創的（名字取什麼沒差，只不過指令是一樣的載東西要靠**git clone**，東西基本上放這裡做，才好改。

**<名詞>**

**Mavlink**:一種通訊協定

**Mavros**:一個轉換中控台，將px4資料封包成ros格式，是一個node

**Node**:可以想成是在ROS的一個一個程式

**Topic**:聯絡node用，名字和可以被存的type可以先被定義好。會收到和送給node資料

（兩者關係可以當成是Node subscribe Topic，Topic的東西變了，會通知這些有subscribe的Node)

**<指令>**

**rostopic list** ==> 看看有哪些topic在運作

**catkin_make** ==>在catkin_ws裡的編譯指令

**pwd** ==>輸出當前工作目錄

**<Q&A>**

Q1.catkin_make 和 catkin_build差別？

Ans:兩個互不認，若先catkin_build後，用catkin_make會有衝突，改用catkin_make_isolated 會多創東西，像是build_isolated、devel_isolated
、logs_isolated等等的資料夾

Q2.catkin 和 rosbuild?

Ans:http://wiki.ros.org/catkin_or_rosbuild

