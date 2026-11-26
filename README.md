# 背景
我的主力设备是一台MacBook Air M2，工作时基本是在公司的Window主机上开发，远程部署在Linux上的边缘盒子上运行。同时，自己一直想有一台自己的主机，学习Docker的使用和家庭媒体服务器。

# 硬件选购过程
## 主机
在某黄色软件以370人民币购入一款 Dell 小主机，型号为OptiFlex3060Micro，卖家已安装一块i5-8400T的CPU，但是缺少内存与硬盘，不过我自己有闲置的2T固态硬盘，以及之前用来给笔记本升级使用的2*8GB内存条。
![主机图片](./picture/dell3060.png)

## 硬盘
由于不考虑数据安全性（存储电视剧/电影），以180人民币购入一块2016年生产的 东芝MQ01ABD100，参数不够完美，但是考虑到是垂直盘，通电时间多方面考虑，也还算可以。 但是，`Reallocated_Sector_Ct`这个值过高，该值表示 坏区被重新映射到新的区域的个数，购买时只关注了通电市场，和厂商归一化后的值

```shell
ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
  1 Raw_Read_Error_Rate     0x000b   100   100   050    Pre-fail  Always       -       0
  2 Throughput_Performance  0x0005   100   100   050    Pre-fail  Offline      -       0
  3 Spin_Up_Time            0x0027   100   100   001    Pre-fail  Always       -       1726
  4 Start_Stop_Count        0x0032   100   100   000    Old_age   Always       -       10235
  5 Reallocated_Sector_Ct   0x0033   098   098   010    Pre-fail  Always       -       360
  7 Seek_Error_Rate         0x000b   100   100   050    Pre-fail  Always       -       0
  8 Seek_Time_Performance   0x0005   100   100   050    Pre-fail  Offline      -       0
  9 Power_On_Hours          0x0032   083   083   000    Old_age   Always       -       6831
 10 Spin_Retry_Count        0x0033   253   100   030    Pre-fail  Always       -       0
 12 Power_Cycle_Count       0x0032   100   100   000    Old_age   Always       -       3362
191 G-Sense_Error_Rate      0x0032   100   100   000    Old_age   Always       -       13823
192 Power-Off_Retract_Count 0x0032   100   100   000    Old_age   Always       -       126
193 Load_Cycle_Count        0x0032   097   097   000    Old_age   Always       -       34953
194 Temperature_Celsius     0x0022   100   100   000    Old_age   Always       -       30 (Min/Max 1/48)
196 Reallocated_Event_Count 0x0032   100   100   000    Old_age   Always       -       45
197 Current_Pending_Sector  0x0032   100   100   000    Old_age   Always       -       0
198 Offline_Uncorrectable   0x0030   100   100   000    Old_age   Offline      -       0
199 UDMA_CRC_Error_Count    0x0032   200   253   000    Old_age   Always       -       0
220 Disk_Shift              0x0002   100   100   000    Old_age   Always       -       0
222 Loaded_Hours            0x0032   088   088   000    Old_age   Always       -       5120
223 Load_Retry_Count        0x0032   100   100   000    Old_age   Always       -       0
224 Load_Friction           0x0022   100   100   000    Old_age   Always       -       0
226 Load-in_Time            0x0026   100   100   000    Old_age   Always       -       271
240 Head_Flying_Hours       0x0001   100   100   001    Pre-fail  Offline      -       0
```

# 系统
考虑系统的简洁性和稳定性，采用了Debian12作为运行环境，安装时去除系统桌面。

# 磁盘相关
##  磁盘挂载
采用`/etc/fstab`进行挂载，使用vim编辑该文件
> /etc/fstab 是 systemd / Linux 标准自带的配置文件
```SHELL
UUID=7be1d1f1-521f-46b3-b161-b521ef8b309d   /mnt/hdd   ext4   noatime,x-systemd.automount,x-systemd.idle-timeout=8min,x-systemd.mount-timeout=5s,nofail   0   2
```
之后， `systemctl daemon-reload`，并启动挂载`systemctl start mnt-hdd.automount`，访问一次自己定义挂载路径，就可以在`lsblk`中看到 设备被成功挂载到了`/mnt/hdd`

## 磁盘自动休眠
**方案：** 硬盘固件自带待机计时器（优先）、用户态守护进程检测空闲再停转（兜底）
安装`hdparm`, 使用`apt install hdparm smartmontools`,
查看当前的配置为
```SHELL
~ ❯ hdparm -B /dev/sda

/dev/sda:
 APM_level      = 254
~ ❯ hdparm -C /dev/sda

/dev/sda:
 drive state is:  active/idle
```
> APM：高级电源管理，1–127 允许盘自动停转；128–254 只省电、不允许自动 spindown

临时下发新的休眠配置，静置10分钟后再使用`hdparm -C /mnt/hdd`观察是否磁盘从idle变为standby
```SHELL
hdparm -B 127 -S 120 /dev/sda
```

持久化配置，编辑`/etc/hdparm.conf`
```
/dev/sda {
    apm = 127
    spindown_time = 120
}
```