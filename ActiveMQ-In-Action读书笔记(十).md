## 监控和管理

### JMX
ActivemMQ开启JMX监控分为两步:
- 启动脚本中打开SUNJMX参数, 使JMX监控工具(比如jConsole)可以连接
- broker配置文件中 &lt;broker&gt;标签属性`useJmx`设置为true, 这样可获取ActiveMQ的MBean信息

除了在启动脚本中可以配置JMX连接属性, 也可以在broker配置文件中通过&lt;managementContext&gt;标签来配置JMX连接属性.
![managementContext标签属性](attachment/img/10/jmx-managementcontext-prop.png)

### 使用Advisory Message监控ActiveMQ
advisory message是broker内部发出的系统消息, 用于已topic方式通知系统内部的事件.启用advisory message方法:
- &lt;broker&gt;标签属性advisorySupport设置为true(此属性默认为true)
- destination的&lt;policyEntry&gt;标签属性sendAdvisoryIfNoConsumers设置为true, 这样即使此destination没有consumer的情况下也会发送advisory消息

### 管理工具
- 命令行工具: 
	- %ACTIVEMQ_HOME%/bin/activemq [start|stop]
	- %ACTIVEMQ_HOME%/bin/activemq-admin 

- web console
- broker logging: 
	- 系统日志:%ACTIVEMQ_HOME%/conf/log4j.properties
	- client日志: -Dlog4j.configuration=[log配置文件路径]
	- broker之间: 安装loggingBrokerPlugin插件