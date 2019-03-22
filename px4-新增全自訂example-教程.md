# 教程目標：

  執行 make px4_sitl_default gazebo_plane 後，於help list 可顯示自定義名稱之Apps且能執行。

# 開始

## Step 1

* 進入Firmware/src/examples資料夾
* 新增一apps資料夾，本教程中以my_folder為例
![my_folder](https://i.imgur.com/097i9SY.jpg)

## Step 2

* 進入 my_folder
* 建立 CmakeList.txt 和 .c（my_simple_test) 

![my_folder_content](https://i.imgur.com/hvUvIiu.jpg)

### .c 內容範例

* 主程式名稱格式最後一定要以_main作結
* EXPORT 與 main 同名
![main_c](https://i.imgur.com/2k6nqpc.jpg)

### CmakeList.txt 內容範例

格式：

    MAIN 主程式名稱（為包含_main）

    SRCS 主程式檔名(.c)

(MODULE 參數目前未知效果)
![CmakeList.txt_content](https://i.imgur.com/eKmbPpG.jpg?1)

## Step 3

* 進入Firmware/boards/px4/sitl
* 編輯default.cmake

於EXAMPLES下新增資料夾名稱（my_folder）
![board makelist](https://i.imgur.com/X9fZM5w.jpg)

## Step 4

* 進入Firmware/build/px4_sitl_default/platforms/posix
* 編輯 apps.cpp 

尋找一大串apps[] = main; 格式的地方，新增一行 apps["主程式名稱（不包含_main)"] = 主程式名稱(my_test_main) ;
![build_c](https://i.imgur.com/dqYZD8V.jpg?1)

# 完成

編譯
![make px4_sitl_default](https://i.imgur.com/fsQlBy1.jpg)

呼叫help list
![help](https://i.imgur.com/DWrC6ZJ.jpg)

![help list](https://i.imgur.com/cfU8FYV.jpg)

執行
![start](https://i.imgur.com/bWrC460.jpg?1)



# Reference

[px4_add_board](https://github.com/PX4/Firmware/blob/master/cmake/px4_add_board.cmake)

[px4_add_module](https://github.com/PX4/Firmware/blob/master/cmake/px4_add_module.cmake)
