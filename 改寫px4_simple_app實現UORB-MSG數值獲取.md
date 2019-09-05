# 程式碼

#include<uORB/topics/sensor_baro.h>

#include<poll.h>

#include<px4_posix.h>

__EXPORT int px4_simple_app_main(int argc, char *argv[]);

int px4_simple_app_main(int argc, char *argv[]){

	PX4_INFO("Start");
	int sensor_sub_fd = orb_subscribe(ORB_ID(sensor_baro));  //訂閱sensor_baro.msg
	px4_pollfd_struct_t fds[] = {
	    { .fd = sensor_sub_fd,   .events = POLLIN },
	};

	int error_counter = 0;

	while (true) {

	    int poll_ret = px4_poll(fds, 1, 1000);
	    if (poll_ret == 0) {
	               /* uORB未給予數值 */
	               PX4_ERR("Got no data within a second");

	           } else if (poll_ret < 0) {
	               /* 重大系統錯誤*/
	               if (error_counter < 10 || error_counter % 50 == 0) {
	                   /* use a counter to prevent flooding (and slowing us down) */  //我也不懂XD
	                   PX4_ERR("ERROR return value from poll(): %d", poll_ret);
	           }
	            error_counter++;

	    }else{
			if (fds[0].revents & POLLIN) {    
				struct sensor_baro_s raw;    //msg_s struct 定義該msg所有訊息
				orb_copy(ORB_ID(sensor_baro), sensor_sub_fd, &raw);
				PX4_INFO("Pressure: %f  \n ",(double)raw.pressure);  //印出氣壓
				PX4_INFO("Temperature: %f",(double)raw.temperature); //印出溫度
			}
	    }
	}
	return 0;
}

# 運行結果

![結果](https://i.imgur.com/om7od31.jpg)

# 問題

* while(PX4_OK)不能用 
* 數值都不變，不知道哪裡錯了