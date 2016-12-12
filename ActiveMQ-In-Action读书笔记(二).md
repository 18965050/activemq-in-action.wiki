## Connector
ActiveMQ内部的Connector分为两类: 
- transport connector: 用于client-to-broker
- network connector: 用于broker-to-broker

connector使用uri(统一资源定位符)来表示. 在ActiveMQ中, uri既可以是简单的类似于`<schema>://<authority>/<path>?query`的方式, 也可以是一个组合uri(composite uri), 请注意组合uri中不要随意插入空格来方便阅读, 这样很可能是uri不能被解析出来

### transport connector
- TCP: `tcp://hostname:port?key=value&key=value`, 这是比较传统的协议连接, 用于大部分情况下, 此中传输方式可保证消息数据的顺序

- NIO: `nio://hostname:port?key=value`. 适用如如下情况: (1)client明显多于broker (2)存在比较严重的网络阻塞(network io时间比较长)

- UDP: `udp://hostname:port?key=value`. 不保证消息顺序, 不可靠.消息可能会丢失. 但由于不存在三次握手等环节,数据传输会比较快

- SSL: `ssl://hostname:port?key=value`. 注意使用时需要生产keystore和truststore

- HTTP/HTTPS: 

- VM: `vm://brokerName?key=value`. JVM内部使用, 不存在网络传输.

### network connector
network connector默认情况下是单向的, 即从一个broker发送消息给另一个broker, 这被称为forward bridge. 但有时候我们希望是双向的, 一个broker不仅向外发送消息, 也接收消息, 此称为duplex bridge.

![单向和双向的network connector](attachment/img/2/network-connector-forward-duplex.png)

- static: `static:(uri1,uri2,uri3,...)?key=value`. 用于broker地址已知的情况下. 本地broker会连接到static中的每一个broker

- failover: `failover:(uri1,...,uriN)?key=value`. 本地broker会挑选一个可用的broker连接. 尝试重连有一个reconnection delay logic策略: 默认情况下,以10ms延迟开始, 不断加倍delay时间, 直到30000ms. 当然, 此策略是可以配置的

- multicast: `multicast://ipadaddress:port?key=value`, 不需要配置具体的IP地址, 用于动态发现的情况. 与其配合使用, client(publish, consumer)调用需使用 `discovery:(discoveryAgentURI)?key=value` 来发现broker

- peer: `peer://peergroup/brokerName?key=value`, 用于vm broker

- fanout: `fanout:(fanoutURI)?key=value`, 用于client连接到多个broker, 一般用在producer连接broker上

![network connector不同方式的比较](attachment/img/2/network-connecto-protocol-compare.png)
