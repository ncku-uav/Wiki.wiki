Mavlink:一種通訊協定

Mavros:一個轉換中控台，將px4資料封包成ros格式，是一個node
———————————-———————————-———————————-———————————-———————————-———————————-———————————
Node:可以想成是在ROS的一個一個程式
Topic:聯絡node用，名字和可以被存的type可以先被定義好。會收到和送給node資料
（兩者關係可以當成是Node subscribe Topic，Topic的東西變了，會通知這些有subscribe的Node)
<指令>
rostopic list ==> 看看有哪些topic在運作