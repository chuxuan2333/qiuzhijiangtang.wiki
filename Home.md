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
 shuttle_task.py        |     执行放货、取货任务链    |       operation(操作类型：取货放货，不可缺省)<br>location_type(货仓类型，不可缺省))<br>shelf_level(货架层数，不可缺<br>direction(货叉伸缩方向，不可缺省))<br>wheel_speed(飞盘爬升速度，可缺省)<br>fork_position(货叉伸出长度，可缺省))<br>fork_speed(货叉伸出速度，可缺省))

2.1 执行脚本前，将脚本shuttle.py第15行的飞盘网关IP地址参数改为飞盘网关实际IP地址。（任务脚本参数在对应的json文件中配置）

2.2 执行其他脚本前，先执行online.py脚本，如果导航失败，请检查网络后再次执行，如果导航成功，查看输出信息里的shuttle_state是否为SHUTTLE_STATE_ONLINE 或者是2 ，若是则飞盘上线正常，否则检查飞盘问题。

飞盘状态说明：
返回值 | 状态 | 备注
:-----------: | :-----------: | :-----------
 0             |     SHUTTLE_STATE_BOOTUP    |       启动中
1        |     飞盘爬升、下降，单个动作    |       abs_target(目标位置)<br>velocity(速度),<br>add_info(附加信息)
2                              |     飞盘上线    |       无
 3        |     货叉伸缩，单个动作    |       abs_target(目标位置)<br>velocity(速度),<br>add_info(附加信息)
 8        |     读取货叉状态   |       无
9     |     读取飞盘状态    |       无
9     |     读取飞盘状态    |       无
9     |     读取飞盘状态    |       无
9     |     读取飞盘状态    |       无
9     |     读取飞盘状态    |       无


