====== TDM 客户端 API ======

===== Server JOIN =====

  * 服务器基本信息
  * 每 五分钟 提交一次 

^ JOIN ^Key                                    ^ Value     ^ K/V or Content ^^
| Key  | [[TDM:client:api:HostName|host]]      | hostname  | 计算机名       ||
| :::  | :::                                   | Hz        | CPU主频        ||
| :::  | :::                                   | type      | CPU型号        ||
| :::  | :::                                   | cpu       | CPU类型        ||
| :::  | [[TDM:client:api:Memory|memory]]      | MemTotal  | 内存大小       ||
| :::  | :::                                   | MemUsage  | 已使用内存     ||
| :::  | :::                                   | SwapTotal | Swap内存       ||
| :::  | :::                                   | SwapUsage | Swap使用内存   ||
| :::  | :::                                   | MemCached | 页缓存         ||
| :::  | :::                                   | MemBuffers| 块缓存         ||
| :::  | [[TDM:client:api:Press|process]]      | process   | 进程数量       ||
| :::  | :::                                   | thread    | 线程数量       ||
| :::  | [[TDM:client:api:Cpu_Load|cpuload]]   | lavg_1    | 一分钟负载     ||
| :::  | :::                                   | lavg_5    | 五分钟负载     ||
| :::  | :::                                   | lavg_15   | 十五分钟负载   ||
| :::  | [[TDM:client:api:Cpu_Usage|cpu]]      | cpu_[id]  | total  | CPU使用率      |
| :::  | :::                                   | :::       | idle   | CPU空闲率      |
| :::  | :::                                   | :::       | iowati | CPU IO等待     |
| :::  | :::                                   | :::       | user   | CPU 用户使用率 |
| :::  | :::                                   | :::       | system | CPU 系统使用率 |
| :::  | [[TDM:client:api:File|file]]          | [filename]| status | 修改状态       |
| :::  | :::                                   | :::       | diff   | 修改后 diff    |
| :::  | :::                                   | :::       | ctime  | 修改时间       |
| :::  | :::                                   | :::       | md5    | 文件MD5值      |
| :::  | [[TDM:client:api:Port|port]]          | [port]    | name   | 程序名字       |
| :::  | :::                                   | :::       | conn   | 端口连接数     |
| :::  | :::                                   | :::       | pid    | 程序PID        |
| :::  | [[TDM:client:api:Net_Usage|net_us]]   | eth[id]   | status | 网卡状态       |
| :::  | :::                                   | :::       | duplex | 工作模式       |
| :::  | :::                                   | :::       | ip     | IP地址         |
| :::  | :::                                   | :::       | mac    | MAC地址        |
| :::  | :::                                   | :::       | speed  | 网卡速度       |
| :::  | :::                                   | :::       | rx_packets | 接收数据包 |
| :::  | :::                                   | :::       | rx_bytes   | 接收比特位 |
| :::  | :::                                   | :::       | rx_dropped | 接受拒绝数据包 |
| :::  | :::                                   | :::       | rx_errors  | 接受错误数据包 |
| :::  | :::                                   | :::       | tx_packets | 发送数据包     |
| :::  | :::                                   | :::       | tx_bytes   | 发送比特位     |
| :::  | :::                                   | :::       | tx_dropped | 发送拒绝数据包 |
| :::  | :::                                   | :::       | tx_errors  | 发送错误数据包 |
| :::  | [[TDM:client:api:Disk_Usage|disk_us]] | [分区]    | Total      | 分区大小   |
| :::  | :::                                   | :::       | Used       | 分区使用   |
| :::  | :::                                   | :::       | Free       | 分区剩余   |
| :::  | :::                                   | :::       | Inodes     | 节点大小   |
| :::  | :::                                   | :::       | IUsed      | 节点使用   |
| :::  | :::                                   | :::       | IFree      | 节点剩余   |
| :::  | [[TDM:client:api:Disk_IO|disk_io]]    | [设备]    | Reads_IO   | 读取IO数   |
| :::  | :::                                   | :::       | Write_IO   | 写入IO数   |
| :::  | :::                                   | :::       | Reads_KB   | 读取字节   |
| :::  | :::                                   | :::       | Write_KB   | 写入字节   |

===== Squid JOIN =====

  * Squid 缓存状态
  * 每小时 提交一次

^ JOIN ^Key                                    ^ Value          ^ K/V or Content ^^
| Key  | [[TDM:squid:cache|squid]]             | ResourcesTotal | 资源数         ||
| :::  | :::                                   | ResourcesHIT   | 资源命中数     ||
| :::  | :::                                   | ResourcesMISS  | 资源未命中数   ||
| :::  | :::                                   | QuestionTotal  | 题库数         ||
| :::  | :::                                   | QuestionHIT    | 题库命中数     ||
| :::  | :::                                   | QuestionMISS   | 题库未命中数   ||
===== Raid JOIN =====

  * Raid 硬盘信息
  * 每天 提交一次

^ JOIN ^Key                                  ^ Value      ^ K/V or Content ^^
| Key  | [[TDM:client:api:Raid|raid]]         | status    | Raid状态       ||
| :::  | :::                                  | level     | Raid等级       ||
| :::  | :::                                  | conn      | Raid硬盘数     ||
| :::  | :::                                  | size      | Raid大小       ||
| :::  | :::                                  | disk_[id] | sn     | SN号   |
| :::  | :::                                  | :::       | type   | 类型   |
| :::  | :::                                  | :::       | temper | 温度   |
| :::  | :::                                  | :::       | size   | 大小   |
| :::  | :::                                  | :::       | lspeed |链接速度|
| :::  | :::                                  | :::       | dspeed |设备速度|

