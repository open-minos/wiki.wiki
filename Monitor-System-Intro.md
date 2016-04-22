本篇对监控系统的简介，受限于本人知识水平，或可能有失偏颇，见谅。

常见的监控系统或者跟监控系统沾边的工具，比较典型的有：Zabbix、Nagios、Cacti、RRDTOOL、OpenTSDB、OpenFalcon、Borgmon、InfluxDB等等，这些工具所解决的问题，也就是监控的问题域。

## 监控的需求来源

主要来源是服务稳定性，线上出了问题，我们希望及时监控到。比如某台机器的load过高、IO过高、内存不够用了；比如某个端口不再监听了、某个进程挂了；比如某个rpc接口调用延迟过高；比如某些http访问5xx过多、超时过多；比如MQ的消息数太多，造成积压；比如当前这一分钟订单量减少、流量下降……

各种各样的监控需求哈，机器的、进程的、服务的、Nginx的、MQ的、业务的、交换机、路由器的、MySQL的、HBase的……

## 监控系统的本质

监控系统用一句话来概括，就是采集数据并做处理的一个系统。所谓的采集数据，就是采集上面讲到的要监控的实体所暴露的指标；所谓的处理，典型的有报警判断与发送、历史数据存储、绘图展示、后期数据挖掘等等。

## 监控数据采集

*所谓的数据采集，就是采集上面讲到的要监控的实体所暴露的指标*

比如某个机器的cpu.idle当前值90%，比如某个机器的disk.io.util当前值75%，比如某个机器的loadavg当前值40，比如某个进程当前状态是存活，比如某个端口当前正常在监听，比如当前MQ中的消息数目是100w，比如某rpc接口当前调用的latency是30ms……

上面都是用自然语言描述的，针对某个具体的指标的当前值，我们可以这么描述：

	{"metric": "cpu.idle", "tags": "host=10.2.3.4", "timestamp": 1461293142, "value": 76.58}
	{"metric": "disk.io.util", "tags": "host=10.45.67.43,device=sda", "timestamp": 1461293142, "value": 56.3}
	{"metric": "qps", "tags": "project=minos,module=backend,instance=10.211.21.13:8080,name=/v1/push", "timestamp": 1461293142, "value": 9867}
	{"metric": "latency", "tags": "project=minos,module=frontend,instance=10.211.21.13:80,name=/v1/events", "timestamp": 1461293142, "value": 7658}

每个`{}`内的部分我们称为一条监控数据，metric表示监控指标的名称，tags是针对监控指标的多维度描述信息，timestamp是采集这条监控指标的时间戳，单位是秒，value是当前这个指标在这个时间戳时采集的值。

## 监控数据处理

监控数据采集到之后要push给监控的Server端，监控Server端会将这些数据存储，并提供Dashboard查看历史数据。监控数据的采集是周期性的，比如机器的cpu.idle，我们可以1分钟采集一次，一天1440分钟，于是会采集1440个值。一台机器不止采集这么一个指标，还会采集很多其他的指标，比如cpu.iowait、cpu.switches、load.1min、disk.io.util、mem.swapfree.percent、net.if.in.bits等等等等。假设一台机器采集300个指标，公司有10w台机器，于是每分钟就会采集到3000w条监控数据。每天就是3000w*1440=432亿条监控数据。这么大数据量对后端的存储要求比较高，于是出现了各种五花八门的解决方案，MySQL、RRDTOOL、OpenTSDB、InfluxDB等等。

