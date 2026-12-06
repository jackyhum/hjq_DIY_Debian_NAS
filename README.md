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

# Openlist安装
原本打算安装alist，但是该开源项目已经商业化，因此转而使用在该项目中fork出来的全新项目OpenList
## 安装
采用官方一键安装命令，注意要以sudo模式下运行
```SHELL
curl -fsSL https://res.oplist.org.cn/script/v4.sh > install-openlist-v4.sh && bash install-openlist-v4.sh
```

安装完成后提示
```TEXT
下载成功，正在安装...
'xterm-ghostty': unknown terminal type.
┌────────────────────────────────────────────────────┐
│ OpenList 安装成功！                           │
│                                                    │
│ 版本信息：v4.2.10                             │
│                                                    │
│ 访问地址：                                    │
│   局域网：http://192.168.1.101:5244/           │
│   公网：  http://xxx.147.115.225:5244/          │
│ 配置文件：/opt/openlist/data/config.json      │
│                                                    │
└────────────────────────────────────────────────────┘
命令行工具安装成功！

现在你可以使用以下命令：
1. openlist          - 快捷命令
2. openlist-manager  - 完整命令

启动服务中...
管理: 在任意目录输入 openlist 打开管理菜单
```

## 将网盘接入
以夸克网盘为例，访问上述`openlist`返回的“局域网地址”,即 [局域网地址](http://192.168.1.101:5244/)

驱动选择“夸克网盘”，`WebDAV 策略`选择“本机代理”，因为目前夸克已屏蔽 302 重定向

> **关于 302 重定向**：正常情况下，服务端并不传输文件本身，而是返回 302 响应，把夸克网盘的真实直链交给客户端，由客户端直连夸克取流。文件流不经过 NAS，既不占用上行带宽，播放速度也最快。
>
> 夸克目前已拒绝这类直链，客户端拿到链接也无法直接访问，因此只能改用“本机代理”：由 NAS 代为从夸克拉取文件，再转发给播放设备。功能上不受影响，但流量全部经过 NAS，播放速度受 NAS 上行带宽限制。

![OpenList 添加夸克网盘存储](picture/openlist1.png)

同时，我们需要填入夸克网盘的`cookie`，用于让`openlist`能够伪装成一个受允许的夸克客户端，向夸克服务器发起各种请求。在添加参数的时候，需要添加挂载路径，这里的遇到了一个坑。以为是将网盘能够像物理硬盘一样，挂载到设备的具体挂载点。事实上，这个所谓的“挂载路径”只不过是，访问的URI，比如，我添加挂载点为`/quark`，我们不能真的在设备的根目录下找到该路径，而是通过
URL访问，即`http://192.168.1.101:5244/quark`的方式访问。

最终呈现的效果为
![成功添加夸克](picture/addQuarkOK.png)
![通过openlist访问夸克中的文件](picture/quarkFiles.png)


# 安装aria2
`openlist`只是一种网盘聚合工具，可以将网盘以webdev等协议，让其他设备，直接访问网盘中的资源。同时，`openlist`提供了离线下载功能，但这需要依赖aria2这个种多线程下载工具

| 组件 | 作用 |
| --- | --- |
| aria2c | 真正执行下载任务，包括 HTTP、BT、磁力链接 |
| AriaNg | Web 管理界面，用于添加任务、查看进度、管理下载 |
| Nginx | 提供 AriaNg 静态网页，并负责 Web 访问 |


规划的文件目录如下
```SHELL
/etc/nginx/
    sites-available/
        ariang

/var/www/
    ariang/
        index.html
        ...

/root/.aria2/
    aria2.conf
    aria2.session

/mnt/hdd/
    downloads/
```

## aria2的安装
安装aria2可以使用命令`apt install -y aria2`，并在`~/.aria2/aria2.conf`路径下，创建配置的文件，并写入如下配置
```SHELL
enable-rpc=true         # 开启RPC端口，允许AiraNG和Openlist进行连接  
rpc-listen-all=false    # 只允许127.0.0.1访问，之后通过nginx的代理访问
rpc-listen-port=6800
rpc-secret=yourSecretCode  # 填入rpc访问的密码
rpc-allow-origin-all=true

dir=/mnt/hdd/downloads   # 下载文件的保存路径
continue=true            # 开启断点续传
save-session=/root/.aria2/aria2.session  # 保存会话到这个文件
save-session-interval=60  # 定时保存会话（秒），避免断电任务丢失

max-concurrent-downloads=3
max-connection-per-server=8 # 单个服务器最大连接数
split=8                     # 文件分片数量
min-split-size=4M           # 小于 1M 的部分不再拆分，避免小文件疯狂建连接
file-allocation=falloc
disk-cache=32M
```

# 安装airiaNG
每次敲命令行管理下载任务太麻烦了，而且aria2 自带的前端功能也比较有限。。所以我用了 GitHub 上很成熟的前端 [AriaNG](https://github.com/mayswind/AriaNg)。该项目只是一组静态 HTML 资源，使用时需要通过 Web 服务承载，也可以借助 Nginx 来反向代理访问。将github下载的静态资源保存在`/var/www/ariang`路径下。随后准备相关配置，用于反向代理该静态资源

Nginx的配置保存的路径为`/etc/nginx/sites-available/ariang`,具体配置如下
```NGINX
server {
    listen 8080;
    listen [::]:8080;

    server_name _;

    root /var/www/ariang;
    index index.html;

    # AriaNg 静态资源
    location / {
        try_files $uri $uri/ =404;
    }

    # aria2 JSON-RPC 反向代理
    location /jsonrpc {
        add_header Access-Control-Allow-Origin  $http_origin always;
        add_header Access-Control-Allow-Methods "POST, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;
        add_header Access-Control-Max-Age       86400 always;
        add_header Vary                         Origin always;

        if ($request_method = OPTIONS) {
            return 204;
        }

        proxy_pass http://127.0.0.1:6800/jsonrpc;
        proxy_http_version 1.1;
        proxy_set_header Host $host;

        proxy_hide_header Access-Control-Allow-Origin;
    }
}
```
根据 Debian 的规范布局，还需要将这个配置文件创建软链接到 `/etc/nginx/sites-enabled`，执行 `ln -s /etc/nginx/sites-available/ariang /etc/nginx/sites-enabled/ariang`，执行 `nginx -t` 检查配置，并执行 `systemctl reload nginx`。

> sites-available：存放所有站点配置文件，不管是否启用。相当于 “仓库”，放全部候选配置。
> 
> sites-enabled：不是直接写配置，一般是软链接，指向 sites-available 里对应的配置。只有在这里存在链接，Nginx 才会加载这个站点。


启动上述操作后，我们可以访问`192.168.1.101:8080/jsonrpc`获取一个观感更好的前端页面来调节`Aira2`的一些配置参数。

# 离线下载中遇到的坑
重申：本人的计划是从openlist中将挂载的网盘下载到相关影视资源到Debian server中，并通过SMB或者WebDev的方式，将媒体资源共享到局域网中的其他设备。为了满足第一步需求“下载”，需要进行下载操作。

在OpenList的“设置“->"其它"中可以看到一个Aria2的配置选项，如果下图所示
![alt text](picture/image-1.png)
但是尝试在挂载网盘，右键选择文件，点击“下载”时又会提示"Failed to send to aria2: AxiosError: Network Error"。实际上，上面的Aria2的配置项，是为OpenList的离线下载功能服务的，该功能描述我直接引用官方文档的描述
> 将一个OpenList外部的资源下载到OpenList所管理的存储中
也就是说，你可以将传入一个外部的下载链接，通过离线下载功能，将资源从互联网上下载到本地，并上传到对应的挂载网盘中
![离线下载](picture/offlineDownload.png)
其实，在Oepnlist中还有一个配置Aria2的RPC参数位置，但是入口非常的隐蔽，
![真正的配置入口](picture/wantSetting1.png)
![真正的配置](picture/wantSetting2.png)
由于我们之前配置了Aria2的配置`rpc-listen-all=false `，拒绝外部设备访问，但是与此同时，我们又配置了Nginx反向代理了`Aria2`的6800端口，所以实际填入的配置为`http://192.168.1.101:8080/jsonrpc`。理论上，这里也可以发送到局域网中任意设备的`Aria2`上，但是这些设备都有对应网盘的专用客户端，这么做有点画蛇添足了。