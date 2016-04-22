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

搞定了数据存储，我们就可以写个web端提供dashboard供用户查看历史监控数据。这里的难点是存储，dashboard倒是没有什么。

我可以可以通过dashboard的各种图表看到服务的一些问题，比如某台机器的disk.io.util持续超过70%，那就要去追查为啥IO如此之高，是什么原因导致的，应该如何优化等等。但是我们不能一整天盯着dashboard呀，一天大部分时间都是安然无事的，如果一直盯着dashboard就是在浪费时间。怎么办？

这就是监控的另一个重要功能了，报警通知。当某些监控指标达到了某个阀值的时候，监控系统主动发条短信或邮件，通知到具体的负责人。这样就可以节省大把时间了。各个监控指标与对应的阀值，以及报警接收人等等，这些信息我们成为报警策略，这些策略要提前在监控的web端配置好，这样系统在收到这些监控指标的时候就可以根据策略来判断，是否应该发送报警。

一条监控策略可能会包含比较丰富的信息，举个例子：

    metric:latency tags:project=minos,module=backend,name=/v1/push func:all(#5)>1000 to:qinxiaohui

解释一下：minos这个项目，backend这个模块，/v1/push这个接口的latency监控数据，如果连续5次超过了1000ms，则触发报警，将报警信息发送给qinxiaohui
