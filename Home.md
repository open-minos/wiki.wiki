Minos是一款普适的监控系统，4个组件，5个repo，均使用Go编写，易于使用、易于运维、易于二次开发。理念灵感来自Zabbix、OpenTSDB、Open-Falcon、Borgmon。

了解Minos之前，请一定先把这篇文章读完：《[监控系统简介](https://github.com/open-minos/wiki/wiki/Monitor-System-Intro)》

## Minos架构设计

![Minos-Infrastructure](https://raw.githubusercontent.com/open-minos/wiki/master/img/infrastructure.png)

简单介绍一下各个组件。

- Frontend：这是Minos的web端，可以在这里查看历史监控数据、配置报警、管理报警接收人、查看未恢复的报警等等。Frontend提供了http接口可以接收push上来的监控数据
- Backend：主要业务逻辑所在的模块，web端接收到数据之后转发给Backend集群，Backend会将数据写入HistoryDB（MySQL），做报警判断，如果产生了报警事件，写入EventQueue（Redis）
- Alarm：读取EventQueue中的报警事件，发送报警邮件或短信
- Housekeeper：清理老旧历史数据







