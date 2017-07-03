## High Availability
ActiveMQ支持主从(*master/slave*)方式的broker集群. 这又分为:
- shared nothing: 每个broker都有自己的message storage
![shared nothing](attachment/img/6/master-slave-sharenothing.png)

  这种情况下, master从producer接收消息, 并传送给slave, 等待slave收到消息并处理过(比如持久化), 然后master再进行消息处理, 最后发送ack给producer
  这种方式存在如下缺点:
	- slave连接到master之前的被处理过的消息不会在slave中复制, 除非master设置了waitForSlave属性(master会一直等待到slave连接到master之后,才会接受消息)
	- master只运行有一个slave, 且slave不能再拥有slave
  shared nothing, 用在允许ActiveMQ有一段不可用时间的情况下

  slave配置如下:
  ```
	<services>
	<masterConnector remoteURI="tcp://remotehost:62001"
	userName="Rob" password="Davies"  />
	</services>
  ```
  slave可选配置为:
![slave可选配置](attachment/img/6/sharenothing-slave-optional.png)

  master可选配置为:
![master可选配置](attachment/img/6/sharenothing-master-optional.png)

- shared storage: broker共享message storage. shared message不需要保证不同broker的数据一致性, 且一个master可以有多个slave. 数据存储方式可分为database和file(KahaDB)

关于ActiveMQ中的复制, 可参考 [http://www.cnblogs.com/hapjin/articles/5665733.html](http://www.cnblogs.com/hapjin/articles/5665733.html "ActiveMQ与HA架构(master/slave)")



## broker集群中的消息处理
### 存储转发
ActiveMQ使用一种**store and forward**的方式来进行消息的转发. 也就是说消息会被先存储在本地broker,再转发到remote broker上.转发是单向的, 但我们可以通过将&lt;networkConnector&gt;标签属性duplex设置为true使其变为双向的

### 网络发现
broker 网络发现可分为:
- dynamic: 通过多播(multicast)或约定(rendezvous)的方式来实现.其缺点一是不能得知哪个broker被发现, 二是只能用在局域网中
- static: 通过static协议明确指定broker地址. 静态发现还有些可配置的属性:
![static网络发现属性](attachment/img/6/network-discovery-static-optional-properties.png)

## 扩展性
- 垂直扩展:　即扩大单个broker的连接数. 有如下方式:
	- 使用NIO
	- 使用线程池:　ACTIVEMQ_OPTS="－Dorg.apache.activemq.UseDedicatedTaskRunner=false"
	- 使用openWire序列化方式, 避免tight encoding消耗CPU资源, 通过wireFormat.tightEncodingEnabled=false连接参数设定
	- 使用optimizeDispatch属性
- 水平扩展: