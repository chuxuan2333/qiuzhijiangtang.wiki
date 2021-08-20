# shuttle无线控制脚本测试说明
## 1. 网络设置

1.1 配置网络，确保机器人，飞盘网关，控制终端在同一个局域网段。

1.2 查看飞盘网关的IP地址如“192.168.3.12”，在终端使用命令“ping 192.168.3.12”和“nc -uv 192.168.3.12 8080”检查IP及PORT是否能正常通信。

1.3 可使用网络调试助手向飞盘网关发送 010080aa280001047679ca，若能收到回复信息，则通信正常。

## 2. 脚本调试
 脚本文件说明：
 脚本 | 功能 | 参数
:----------- | :-----------: | :-----------
 shuttle.py                        |     定义飞盘模型    |       无
 shuttle_moving.py        |     飞盘爬升、下降，单个动作    |       abs_target(目标位置)<br>velocity(速度),<br>add_info(附加信息)
 shuttle_online.py                               |     飞盘上线    |       无
 fork_moving.py        |     货叉伸缩，单个动作    |       abs_target(目标位置)<br>velocity(速度),<br>add_info(附加信息)
 fork_read.py        |     读取货叉状态   |       无
 moving_read.py       |     读取飞盘状态    |       无
 shuttle_task.py        |     执行放货、取货任务链    |       operation(操作类型：取货放货，不可缺省)<br>location_type(货仓类型，不可缺省))<br>shelf_level(货架层数，不可缺省)<br>direction(货叉伸缩方向，不可缺省))<br>wheel_speed(飞盘爬升速度，可缺省)<br>fork_position(货叉伸出长度，可缺省))<br>fork_speed(货叉伸出速度，可缺省))

2.1 执行脚本前，将脚本shuttle.py第15行的飞盘网关IP地址参数改为飞盘网关实际IP地址。（任务脚本参数在对应的json文件中配置）

2.2 执行其他脚本前，先执行online.py脚本，如果导航失败，请检查网络后再次执行，如果导航成功，查看输出信息里的shuttle_state是否为SHUTTLE_STATE_ONLINE 或者是2 ，若是则飞盘上线正常，否则检查飞盘问题。

飞盘状态说明：
返回值 | 状态 | 备注
:-----------: | :-----------: | :-----------
0      |     SHUTTLE_STATE_BOOTUP    |       启动中
1      |     SHUTTLE_STATE_STANDBY    |       就绪
2      |     SHUTTLE_STATE_ONLINE   |       上线
3      |     SHUTTLE_STATE_CONFIG_ERROR    |       配置ERROR
8      |     SHUTTLE_STATE_FAULT   |       状态ERROR
9      |     SHUTTLE_STATE_LOW_BOOTUP_VOLTAGE    |       电压过低
b     |     SHUTTLE_STATE_MAIN_SERVO_INIT_ERROR    |       主伺服初始化错误
c     |     SHUTTLE_STATE_MAIN_SERVO_BRAKE_FEEDBACK_ERROR    |       主伺服制动反馈错误
d     |     SHUTTLE_STATE_MAIN_SERVO_BRAKE_SIGNAL_ERROR    |       主伺服制动信号错误
e     |     SHUTTLE_STATE_ESTOP_TRIGGERED    |       紧急停止触发
f      |     SHUTTLE_STATE_BRAKE_HARDWARE_OVERRIDE_TRIGGERED   |       制动硬件触发

2.3 执行脚本shuttle_task.py前，请确认参数正确，使用脚本shuttle_moving.py，fork_moving.py调试和确认实际参数。

2.4 任务链脚本的调用

任务 ：AGV从站点LM1去站点LM2取货。

Step1: AGV从站点LM1导航到站点LM2, JackLoad.<br>
```
{
        "id": "LM2",
        "source_id": "LM1",
        "task_id": "12345678",
        "operation":"JackLoad"
}
```

step2: 在LM2站点，飞盘从货架0层取货.<br>
```
{
        "operation": "script",
        "id": "SELF_POSITION",
        "source_id": "SELF_POSITION",
        "task_id": "123456",
        "script_name": "shuttle_task.py",
        "script_args": {
             "operation": "load",
             "location_type": "shelf",
             "shelf_level": 0,
             "direction": "left",
             "wheel_speed": 60000,
             "fork_position": 580000,
             "fork_speed": 50000
         }
}
```

2.5 shuttle_task.py脚本执行后，会在同目录下自动生成 /params/shuttle_task.json参数配置文件,roboshop运行时传入的参数优先级高于json文件配置参数，部分参数说明如下(其余参数说明见上表)：
参数 | 说明 | 备注
:-----------: | :-----------: | :-----------
ip      |     飞盘网关IP地址    |       
port      |     飞盘网关端口号    |       
adjust_height      |     取货、放货时飞盘调整高度   |       数值9000对应15mm
shuttle_deviation   |   飞盘爬升误差   |   数值9000对应15mm
fork_deviation   |   货叉伸缩误差   |   数值10000对应21.2mm
max_try_times   |  最大读取次数   |   数值9000对应15mm
roller_high   |   滚筒线取放货上位高度   |   数值9000对应15mm
roller_low   |   滚筒线取放货下位高度   |   数值9000对应15mm
roller_fork_diff   |   滚筒线货叉左右伸缩差值   |   数值9000对应15mm
shuttle_add_info   |   飞盘移动附加信息   |   默认为3
fork_add_info   |   货叉伸缩附加信息   |   默认为3







